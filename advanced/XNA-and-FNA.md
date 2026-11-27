<!-- crumb --><sub>Advanced</sub><!-- /crumb -->

tModLoader runs Terraria for PC on [FNA](https://fna-xna.github.io/), a
rewrite of Microsoft's XNA, and your mod's `Vector2`, `SpriteBatch`, `Effect` and
`GraphicsDevice` come from it. The phone game is different, and this page says
how, so you know what to expect when you port drawing code.

## Why it is not the same XNA

Terraria Mobile is built on Unity. Its developers wrote their own
`Microsoft.Xna.Framework` on top of Unity: a `Texture2D` wraps a Unity texture,
`SpriteBatch` builds Unity meshes, and Unity owns the window, the graphics card
and the frame. That layer is compiled into the game's machine code with the
rest of it, so it cannot be swapped for FNA.

What Bunny Loader does instead is give your mod FNA's API over the phone's
layer:

- The game's own XNA types are exposed as they are (see
  [Under the hood](Under-the-Hood)). Where their names and members match FNA,
  tModLoader code compiles and runs unchanged.
- What the phone lacks is written in `BunnyLoader.dll` on top of what the game
  has: `Texture2D.SetData`/`GetData`, `BasicEffect`, `DrawUserPrimitives`,
  vertex buffers, the `Matrix` operators, `EffectParameter.GetValue*`...
- What belongs to the engine the game already owns (the window, the game loop,
  device setup, XACT audio, video) is left out.

Of FNA's 270 public types, 79 are complete in Bunny Loader. The
[full inventory](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/docs/historico/inventario-fna.md)
lists every type and what is missing from it, and
[How the FNA layer was built](How-the-FNA-Layer-Was-Built) tells how the
number grew, with what was measured on the way.

## Area by area

| Area | Status | What to know |
|---|---|---|
| Math: `Vector2/3/4`, `Matrix`, `Rectangle`, `Point`, `Quaternion`, `Plane`, `MathHelper` | Same, from FNA | Written in C# from FNA's code, so it behaves as on PC (see below) and runs without calling the game. FNA's constructors, operators and `==` are there, as are `BoundingBox`, `BoundingSphere`, `BoundingFrustum`, `Ray` and `Curve`. A few overloads that take arrays are missing |
| `Color` | Same, other namespace | It is `Microsoft.Xna.Framework.Graphics.Color`. Add `using Microsoft.Xna.Framework.Graphics;` (tModLoader files usually have it); the full name `Microsoft.Xna.Framework.Color` does not compile |
| `SpriteBatch` | Same, with limits | `Begin`, `Draw`, `DrawString` (also with a `StringBuilder`) and `End` work, and the matrix passed to `Begin` moves what you draw. `SpriteSortMode.Texture`, `BackToFront` and `FrontToBack` compile and draw in order, like `Deferred`: the phone keeps no layer depth to sort by |
| Shaders (`Effect`) | Works from `.fxc` | A mod's `.fxc` loads with `Request<Effect>` and draws sprites, dyes and `MiscShaderData` ([Graphics](Graphics#can-a-mod-draw-sprites-with-its-own-shader)) and screen effects ([Screen effects](Screen-Effects#can-i-use-a-compiled-hlsl-effect-fxc)). `new Effect(device, bytes)`, `Clone()` and the parameters' class, type, semantic and annotations work too. `.xnb` effects are missing |
| Textures | Works on a mod's own | `new Texture2D`, `SetData`, `GetData`, `FromStream`, `SaveAsPng` ([Graphics](Graphics#textures-made-in-code)). The game's textures are atlases and palettes, so reading or writing them throws |
| Primitives | Works, with limits | `DrawUserPrimitives`, `DrawUserIndexedPrimitives`, vertex and index buffers, `BasicEffect` ([Graphics](Graphics#primitives-trails-beams-and-custom-shapes)). Vertices are transformed in C# by the effect's matrix, so an effect's own vertex shader code does not run. The device's `BlendState` applies to them; its sampler and rasterizer states do not |
| Render targets | Missing | Drawing into a `RenderTarget2D` and reading it back need parts of Unity that the game build removed. For full-screen effects, use [screen effects](Screen-Effects) |
| `GraphicsDevice` state | Partly | `Textures[n]` and `BlendState` work for primitives. `SamplerState` and `RasterizerState` go to `SpriteBatch.Begin`; set on the device, they do not change primitives |
| Input | Through the game | `Main.keyState`, `Main.mouseX`... are the game's, fed by touch on the phone ([Touch buttons](Touch-Buttons)). `TouchPanel` and text input are missing |
| Audio | Through the game | Play sounds with `SoundEngine` and `SoundStyle`, music with `MusicLoader`, as in tModLoader. XACT (`AudioEngine`, `SoundBank`, `WaveBank`) and `MediaPlayer` are not for mods |
| Content | Through Bunny Loader | Load with `Mod.Assets.Request` and `ModContent.Request`, as in tModLoader. `ContentManager` and `ContentReader` are not for mods |
| `Game`, window, device setup | Not for mods | `Main.instance`, `Main.graphics.GraphicsDevice` and `Main.screenWidth`/`screenHeight` are there; creating a device or a window is not |

## Game objects are structs

A `Texture2D`, an `Effect` or a `GraphicsDevice` from the game is a small
struct that points at the game's object, so check `texture.IsNull` instead of
`texture == null` ([Values and objects](Values-and-Objects#is-it-there)).
Setting a property through them works as in tModLoader:
`Main.instance.GraphicsDevice.Textures[0] = texture;` and
`Main.instance.GraphicsDevice.Indices = buffer;` both compile.

## Screen size and projections

`Main.screenWidth` and `Main.screenHeight` are the game's virtual screen,
which the phone scales up to the real one (on a 1600x900 emulator, the world
was drawn in 578x324 and the interface in 1019x573). Build your projections
from them, as on PC:

```csharp
Matrix projection = Matrix.CreateOrthographicOffCenter(0, Main.screenWidth, Main.screenHeight, 0, -1, 1);
```

`Main.GameViewMatrix.NormalizedTransformationMatrix` is built the same way, so
code that uses it lines up. `GraphicsDevice.Viewport` is the physical screen,
so do not use it for positions.

## Math that differs from the phone's own

The phone game has its own XNA math, and in a few corners it gives other
results than XNA and FNA. Your mod gets FNA's answer, the one it gets on PC
([How the FNA layer was built](How-the-FNA-Layer-Was-Built) tells how this
was found):

- `Matrix.CreateRotationY` turns the other way on the phone; FNA's has
  `M13 = -sin`.
- `MathHelper.Clamp` with `min` above `max` returns `min` (the phone returns
  `max`), and `WrapAngle(-Pi)` returns `Pi`.
- `Rectangle.Intersects` is false for a rectangle of zero width or height
  that only touches the other one.
- `Matrix.Divide(a, b)` divides element by element (the phone multiplies by
  the inverse), and `Quaternion.Concatenate(a, b)` is `b * a`.
- `Color.Multiply` clamps each channel to 0-255 (with a negative scale the
  phone lets the byte wrap), and `Color.Lerp` truncates instead of rounding.
- `Matrix.CreateShadow` does not normalize the plane, as in FNA.
- `Vector2/3/4.Transform` by a `Quaternion`, `Matrix.Lerp`,
  `Matrix.CreateFromAxisAngle`, `Matrix.CreatePerspective`,
  `Matrix.CreatePerspectiveOffCenter` and `Plane.Transform` work, while the
  phone's own versions throw `NotImplementedException`.

## The SpriteBatch matrix

Bunny Loader applies the matrix passed to `SpriteBatch.Begin` by moving the
corners of what you drew before the batch reaches the screen, so scale,
rotation and translation look as on PC. Since the graphics card never gets
the matrix, an effect's own vertex shader does not see it, and a matrix that
mixes `Main.GameViewMatrix.TransformationMatrix` with your own is applied on
top of the game's own flip when the player's gravity is reversed. The game's
matrices on their own (`TransformationMatrix`, `ZoomMatrix`,
`Main.UIScaleMatrix`) move nothing, because the phone zooms by changing the
virtual screen.

Moving the corners costs little. On a Galaxy A15, a sprite drawn with your own
matrix in a `Deferred` batch took 342-362 ns against 306-341 ns without one.
In an `Immediate` batch every sprite is drawn on its own, so the corners are
moved once per sprite, which adds about 140 ns to each (measured on the MuMu
emulator).

## Effects and primitives

`MiscShaderData.Apply()` does what it does on PC: it sets `uColor`, `uOpacity`,
the images and, with `UseProjectionMatrix(true)`, the `MatrixTransform`
matrix.

The phone turns every `Draw` batch and every primitive call into one game
mesh, so a trail drawn in one call is much cheaper than the same trail drawn
one segment at a time.

## The game thread

Effects, primitives and textures run on the game thread. Create and use them
in hooks, drawing code, `SetStaticDefaults` or later; while the mod loads
(`Load`), textures and effects throw `InvalidOperationException`.

<!-- nav -->

---

<p align="center"><a href="Graphics">← Graphics</a> &nbsp;·&nbsp; <a href="Screen-Effects">Screen effects →</a></p>
<!-- /nav -->
