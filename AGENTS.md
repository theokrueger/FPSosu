# AGENTS.md — FPSosu

FPSosu is a ruleset for **osu! lazer** that turns standard osu! into a **3D first-person aim trainer**. The flat 2D playfield is embedded into a 3D world, then projected back onto the screen through a camera that the mouse rotates.

## Core Concept

- Hit objects keep their **real osu! playfield positions**. Only their drawable position and scale are rewritten each frame, by projecting them through the camera.
- **Mouse movement (or tablet pen position) rotates the camera** (yaw and pitch) instead of moving the cursor. The input source is selectable in settings.
- The **crosshair stays fixed at the centre of the playfield**. Objects sweep across the screen as the camera turns.
- Aiming at an object means rotating until it sits under the crosshair. That is where hits are registered, so hit detection, slider tracking, spinners, judgements, scoring and star rating are all inherited from osu! unchanged.

## Architecture

`FPSosuRuleset` is what the game registers, and `DrawableFPSosuRuleset` extends `DrawableOsuRuleset`. Extending the *drawable* osu! ruleset is required, not cosmetic: several stock osu! mods (Classic, Relax, Autopilot) cast `drawableRuleset` to `DrawableOsuRuleset`, so the entire standard mod set keeps working.

`FPSosuRuleset` itself does **not** derive from `OsuRuleset` - see [Ruleset registration](#ruleset-registration) for the reason. All of osu!'s behaviour is inherited by `FPSosuOsuRuleset`, an internal ruleset which is never registered with the game, and `FPSosuRuleset` forwards to it.

| File | Purpose |
| ---- | ------- |
| `FPSosuRuleset.cs` | The registered ruleset. Reports FPSosu's identity and forwards everything else to `FPSosuOsuRuleset`. Deliberately not an `ILegacyRuleset` |
| `FPSosuOsuRuleset.cs` | Internal `OsuRuleset` which gameplay actually runs on. Inherits hit objects, scoring, mods, difficulty, skinning and replays from osu!, and hosts what FPSosu overrides (mod list, icon, config, settings) |
| `Projection/FPSosuProjector.cs` | Pure projection math: playfield ↔ world ↔ screen, plus the camera-angle inverse. No framework dependencies, fully unit tested |
| `Projection/FPSosuProjectionMode.cs` | `Dome` (playfield wrapped on a sphere) or `Plane` (flat rectangle in space) |
| `Projection/FPSosuCamera.cs` | Camera yaw/pitch, clamped so the beatmap can never end up behind the player |
| `UI/FPSosuPlayfield.cs` | Projects every alive hit object each frame and drives the playfield boundary |
| `UI/FPSosuCrosshairContainer.cs` | The centred crosshair which replaces the osu! cursor |
| `UI/FPSosuPlayfieldBoundary.cs` | Draws the edge of the playfield as it sits in the world, so the beatmap has a visible frame of reference |
| `UI/DrawableFPSosuRuleset.cs` | Wires playfield, input manager, camera, replays and settings together |
| `UI/FPSosuSettingsSubsection.cs` | Exposes the projection and camera settings |
| `Configuration/` | `FPSosuRulesetConfigManager` (derives from `OsuRulesetConfigManager`) owning a nested `FPSosuConfigManager` for FPS-specific settings |
| `Replays/` | Replay playback (aims the camera) and recording (stores the aimed playfield point) |

### Projection Math

Two settings shape the projection, and they are deliberately **independent**:

- **Field of view** is zoom. It sets the focal length, controlling how large everything appears. Object scale is
  proportional to the focal length, so zooming in enlarges notes and zooming out shrinks them; at the default field
  of view a centred resting note keeps its natural osu! size.
- **Playfield span** is the angular width of the beatmap in the world, controlling how far the player must physically turn to cross it. This is the aim-training workload.

`PlayfieldToWorld` places a playfield position in the world; `WorldToPlayfield` projects it back through the camera; `PlayfieldToCameraAngles` and `CameraAnglesToPlayfield` are exact inverses of each other (verified to ~1e-14) and are what let autoplay and replays aim by rotation.

In `Dome` mode the playfield offset is treated as arc length on a sphere, so equal playfield distances always cost equal angular movement. The dome radius cancels out of both position and scale. In `Plane` mode the beatmap stays a flat rectangle, so its edges require progressively more turning, like a flat monitor target.

Because a smaller playfield span packs objects closer together, object size also scales with the span, keeping circles proportional to the gaps between them. Sliders are an extended shape, so they are projected by their head and tail rather than a single point; this keeps the whole body following the perspective instead of the far end swimming as the camera turns.

Spinners are projected like any other object, so they sit at the centre of the beatmap and move with the world as the camera turns. They are sized from the playfield (`FPSosuProjector.CentreScale`, i.e. field of view and span) rather than from the perspective scale, because a spinner sits at a fixed distance at the playfield centre: the perspective scale would grow it as the camera turned it off-axis, which changes how fast the same rotation reads. Their own input is bypassed entirely: `project` clears `HandleUserInput`, which is what makes a hit object stop propagating input to its subtree, so the rotation tracker never sees the cursor; rotation is added straight to the tracker from camera movement, and the spinner is marked as started directly rather than by the tracker's own tracking. Spinners are also exempt from culling, because turning to spin pushes them off the playfield and eventually behind the camera: `AlwaysPresent` is set, the projected position is clamped to the playfield, and a spinner that passes behind the camera is held where it was last drawn. A spinner that vanishes mid-spin cannot be completed.

### Input Handling

`FPSosuInputManager` turns movement of the parent input manager's cursor into camera rotation. Which device supplies it is chosen by the **Input source** setting (`FPSosuRulesetSetting.InputSource`).

In **Mouse** mode it rotates the camera by the movement each `MouseMoveEvent` reports. Driving rotation from the event (rather than polling the parent cursor's position) applies every movement exactly once and keeps a stale cursor position from turning the camera; this matters on platforms which cannot warp the pointer, where an attempted recentre used to feed the old position back as a huge movement.

The parent cursor is still bounded, though: osu! confines it to the window during gameplay (osu-framework's `UserInputManager` clamps every position change while the window's cursor state is `Confined`), and raw input does not escape that, because the framework turns raw deltas into a clamped position before the ruleset sees them. Once the cursor rests against an edge, movement in that direction produces no delta and stops turning the camera. The vertical range runs out first because the window is shortest that way, and in practice it is the bottom, because the cursor is often low on screen when gameplay starts; at the default span the bottom row needs about 1300 counts of travel, far more than half a window.

So in Mouse mode, after each movement, `recentreParentCursor` moves the cursor of the input manager which owns the position (the first one up the chain that is not a pass-through mirroring its parent) back to the crosshair, and resets the measuring point to the crosshair so the move it raises is not counted as aim. It only does this when that cursor was last moved by a `MousePositionRelativeInput`, i.e. raw input is in effect: relative movement is added to wherever the cursor is, so no OS warp is involved and it works on every platform. Absolute reports (raw input off, a tablet, touch) carry the OS pointer's real position, which would undo the recentre as a jump, so they are left alone. Unbounded turning therefore requires osu!'s relative (raw) mouse input; in absolute mode the cursor eventually reaches the window edge and that direction stops until it is moved back.

In **Tablet (mouse sensitivity)** mode the pen's *absolute* position points the camera directly, with the pen at the crosshair looking straight ahead, turned at the same rate per unit of movement as the mouse. This is what a graphics tablet reports (osu! reads it through OpenTabletDriver and re-asserts it every report), so the relative path cannot serve it. Absolute modes therefore never override the parent cursor: a tablet would undo the override on its next report.

In **Standard tablet style** mode the pen is mapped onto the beatmap instead: `FPSosuPlayfield.ScreenToPlayfieldAngles` converts the pen's screen position into a playfield position and then into camera angles, so the pen points at a beatmap position exactly as it does in standard osu!. The playfield's own transform does not move with the camera (only the hit objects inside it do), so the conversion is stable from frame to frame. Sensitivity deliberately does not apply here, because the playfield span already defines how far the pen must travel to cross the beatmap.

The mouse and **Tablet (mouse sensitivity)** modes share one scale (`radiansPerLocalUnit()`), so the same movement turns the camera the same distance either way and the Sensitivity slider keeps its meaning when the source changes; a tablet's total turn range is simply its active area scaled by sensitivity. Standard tablet style derives its range from the playfield span instead.

The manager's own cursor is always pinned to the crosshair, which is where hits are registered.

Camera control is gated on `UseParentInput`, which the drawable ruleset clears while paused and a replay handler clears during replays. While paused this leaves the cursor free to navigate the pause menu, and forgetting the last cursor position means the movement made over the menu is not applied as a jump on resume. The last cursor position is also forgotten whenever the input source changes, so switching devices does not turn the camera by the distance between them. Only the input manager hosting the playfield drives the camera; the ruleset creates a second input manager for the resume overlay, and that one has camera control disabled so overlay cursors stay free.

Smooth mouse control relies on **relative (raw) mouse input** being enabled in osu!'s input settings; both tablet modes rely on osu!'s tablet input being enabled.

Two deliberate deviations from osu!: the playfield's storyboard alignment shift is disabled (the crosshair must be at the true view centre), and the resume overlay is `DelayedResumeOverlay`, because the standard one requires clicking a specific position which is impossible with a locked cursor.

## Building & Testing

```bash
dotnet build   # must be 0 errors, 0 warnings
dotnet test    # 76 tests
```

Tests cover the projection invariants (round-trips, span/FOV independence, clamping), the camera, and real gameplay through `PlayerTestScene`. The key end-to-end check is `TestSceneFPSosuAutoplay`: autoplay must build combo with **zero misses** while the camera rotates, which proves the projection preserved playability. `TestSceneFPSosuPlayer` also covers the input sources: tablet modes must point the camera from the pen's absolute position without overriding the cursor, **Tablet (mouse sensitivity)** must turn as far per unit of movement as the mouse, and **Standard tablet style** must land the pen on a beatmap position regardless of the Sensitivity slider.

The test input manager never confines its cursor, so edge clamping cannot show up by accident. `TestRawMouseReachesBeatmapEdgeDespiteConfinedCursor` simulates it explicitly: it starts the cursor 10 pixels from the bottom, moves it down with relative input clamped to the test area as osu! would, and requires the camera to reach the bottom of the beatmap. `TestAbsoluteMouseIsNotRecentred` guards the other side: absolute input must never be recentred.

`TestFPSosuPlayfieldBoundary` checks that every border vertex is drawn where it was projected, in both projection modes. This is not a formality: a `Path` draws its vertices relative to the top-left of its bounding box, and that box is grown from the origin rather than from the vertices (`Path.vertexBounds` starts its minimum at zero), so a run which sits entirely in positive playfield coordinates has a box top-left of zero. Offsetting such a run by its own minimum displaces the whole run, and because the border is only split into separate runs once the camera turns, the mistake is invisible at rest.

`TestFPSosuRulesetRegistration` reproduces the registration bug described below against a real ruleset store, and `TestFPSosuRulesetSurface` fails if the registered ruleset stops forwarding an osu! override (which is what makes osu! updates safe).

### Package versions

The `ppy.osu.Game` and `ppy.osu.Game.Rulesets.Osu` references must **never** be newer than the game release people actually run. Bumping them past the installed client does not fail loudly, it makes the ruleset silently vanish from the game.

The reference is compiled into the assembly as an exact `AssemblyRef` version. A ruleset that asks for an assembly *older* than the one the game has loaded still binds to it, which is why pinning below the client is always safe. Asking for a *newer* one makes the runtime raise `AppDomain.AssemblyResolve`, and osu!'s handler (`RulesetStore.resolveRulesetDependencyAssembly`) resolves dependencies by substring match on the requested name, keeping the highest version among the matches. `"osu.Game.Rulesets.Osu, Version=..."` contains `"osu.Game"`, so the handler hands back **`osu.Game`** for it, and every type in the osu! ruleset then fails to load:

```text
Could not load type 'osu.Game.Rulesets.Osu.OsuRuleset' from assembly 'osu.Game, Version=...'
```

That surfaces as `ReflectionTypeLoadException` out of `RulesetStore.addRuleset`, one error per osu! type, and the ruleset is dropped. The current pin (2026.916.0) is the newest package which does not exceed the last **lazer stable** release (2026.1005.0); newer package versions come from tachyon tags and require a tachyon client. Before bumping, check that osu! has published a release at least as new as the package, and after bumping, install the built DLL into `~/.local/share/osu/rulesets` and confirm the game logs no `An issue with ruleset "FPSosu" occurred`.

## Key Bindings

Inherited from osu!: Z / left mouse = left button, X / right mouse = right button, C = smoke.

## Design Principles

1. **Inherit, don't reimplement** — hit objects, mods, scoring and difficulty all come from `OsuRuleset`. Only projection, camera and cursor behaviour are customised.
2. **Keep the math pure** — `FPSosuProjector` has no framework dependencies so the geometry can be tested directly.
3. **Never strand the player** — camera rotation is clamped to the beatmap's angular extent, so every object stays reachable.
4. **Never claim another ruleset's online ID** — the registered ruleset must not implement `ILegacyRuleset` (see below).

## Ruleset registration

How a ruleset is registered decides whether the game will show it at all, so this is the sharpest edge in the project.

`RealmRulesetStore.prepareDetachedRulesets` registers `ILegacyRuleset` implementations **first**, and keys their database rows on `RulesetInfo.OnlineID` rather than on their instantiation info - a row is only written when no row with that online ID exists yet. `RulesetInfo.ShortName` is the primary key, so re-registering under a new online ID does not update the existing row, it throws `RealmDuplicatePrimaryKeyValueException` out of the store constructor.

Every ruleset which is *not* itself a legacy ruleset reports an online ID of `-1`, because that is the fallback in `Ruleset.RulesetInfo`:

```csharp
OnlineID = (this as ILegacyRuleset)?.LegacyID ?? -1,
```

So a ruleset which is an `ILegacyRuleset` and also reports `-1` (the obvious choice for a ruleset derived from osu!, which must keep away from osu!'s ID of 0) shares that ID with every ordinary custom ruleset. Whichever custom ruleset registered first takes the `-1` slot, and the derived one never gets a row at all: it is then silently absent from the game, with **no error logged anywhere**, because the code which reports failures is only reached for rulesets which do have a row.

This is why `FPSosuRuleset` derives from `Ruleset` rather than `OsuRuleset`, and forwards to `FPSosuOsuRuleset` (an internal `OsuRuleset`) instead. Not being an `ILegacyRuleset` is what makes the store key its row on the registered type, which works alongside any number of other custom rulesets, and makes a re-registration update the existing row rather than colliding with it.

Consequences to keep in mind when editing:

- `FPSosuOsuRuleset` must stay non-public: the store registers the first **public** `Ruleset` subclass in the assembly.
- Every member `OsuRuleset` overrides must be declared on `FPSosuRuleset` too, otherwise the game's UI keeps asking the registered ruleset and gets `Ruleset`'s much emptier default (no star ratings, wrong score breakdown, no editor). `TestFPSosuRulesetSurface` enforces this, so a new osu! override shows up as a failing test rather than as a missing feature.
- `FPSosuOsuRuleset` reports the same `ShortName`, `Description` and online ID as `FPSosuRuleset`, so gameplay is still attributed to FPSosu rather than to osu!.

This affects any custom ruleset derived from osu!, osu!taiko, osu!catch or osu!mania, not just this one - the underlying store behaviour is an upstream bug.
