<!-- crumb --><sub>Advanced</sub><!-- /crumb -->

The drawing API under your mod: shaders on sprites, a font of your own,
textures made in code, and primitives for trails and beams. The code is
tModLoader's; what the phone does differently, and why, is in
[XNA and FNA on mobile](XNA-and-FNA).

## Can a mod draw sprites with its own shader?

> [!NOTE]
> Sprite shaders are new: they come with Bunny Loader 0.5.14 and were
> tested on the emulator before reaching phones. Report what breaks.

Yes, with the same code as in tModLoader. A shader there is an HLSL file
compiled on Windows by `fxc` into an `.fxc` (see
[Screen Effects](Screen-Effects#can-i-use-a-compiled-hlsl-effect-fxc) for how
to build one). Put the `.fxc` in the mod and request it as an `Effect`: the
result is a game `Effect` that armor dyes, `MiscShaderData`,
`SpriteBatch.Begin(..., effect, ...)` and `EffectPass.Apply()` all accept. The
phone has no HLSL, so Bunny Loader turns each pass into GLSL with
[MojoShader](https://github.com/icculus/mojoshader) when the effect loads, and
draws the sprites of that pass with it.

### How do I make a dye?

This is the Example Mod's dye, the same file as tModLoader's:

<!-- shot name="sprite-shader-dye" title="Content/Items/ExampleDye.cs" -->
<p align="center"><img src="images/code/sprite-shader-dye.png" alt="Code: Content/Items/ExampleDye.cs" width="1034"></p>

<details>
<summary>Copy this code</summary>

```csharp
public override void SetStaticDefaults()
{
    if (!Main.dedServ)
    {
        GameShaders.Armor.BindShader(
            Item.type,
            new ArmorShaderData(Mod.Assets.Request<Effect>("Assets/Effects/ExampleEffect"), "ExampleDyePass") // (1)
        );
    }
}

public override void SetDefaults()
{
    int dye = Item.dye; // (2)
    Item.CloneDefaults(ItemID.GelDye);
    Item.dye = (byte)dye;
}
```

</details>
<!-- /shot -->

`Mod.Assets.Request<Effect>` finds `Assets/Effects/ExampleEffect.fxc` in the mod
**(1)**, and `"ExampleDyePass"` is the name of a pass inside it.
`BindShader` gives the item a shader id, which `Item.dye` keeps through
`CloneDefaults` **(2)**; the only difference from tModLoader is the `(byte)`,
because `Item.dye` is a byte on mobile. The game does the rest: when a player
wears the dye, `ArmorShaderData` fills `uColor`, `uTime`, `uSourceRect`,
`uImageSize0` and the other parameters and the armor is drawn with the pass.

`ExampleEffect.fx` takes the color of each pixel and pushes one channel to the
maximum, picked by `uTime % 4`. On silver armor that gives red, green and blue
for a second each, then the armor's own colors:

<p align="center"><img src="images/game/sprite-shader-dye.webp" alt="Silver armor drawn with the Example Dye four seconds in a row: red, green, blue, then its own gray and gold" width="560"></p>

<p align="center"><sub>The Example Dye on silver armor, one second apart.</sub></p>

The game's armor textures store a palette index instead of a color, with the
alpha in a second texture. Your shader does not see that: `uImage0` arrives as
the colors the game would draw, with premultiplied alpha like on PC.

### How do I apply a shader while drawing an NPC?

With a `MiscShaderData`, a shader with a name that any code can apply. The
Example Mod's `ExampleDeathAnimation` (tModLoader's old `DeathAnimation`) is an
NPC that dissolves when it dies:

<!-- shot name="sprite-shader-death" title="Content/NPCs/ExampleDeathAnimation.cs" -->
<p align="center"><img src="images/code/sprite-shader-death.png" alt="Code: Content/NPCs/ExampleDeathAnimation.cs" width="1078"></p>

<details>
<summary>Copy this code</summary>

```csharp
public override void SetStaticDefaults()
{
    Main.npcFrameCount[Type] = 2;
    if (!Main.dedServ)
    {
        GameShaders.Misc["ExampleMod:DeathAnimation"] = new MiscShaderData(
            Mod.Assets.Request<Effect>("Assets/Effects/ExampleEffectDeath"), "DeathAnimation")
            .UseImage1("Images/Misc/Perlin"); // (1)
    }
}

public override bool PreDraw(SpriteBatch spriteBatch, Vector2 screenPos, Color drawColor)
{
    Main.spriteBatch.End();
    Main.spriteBatch.Begin(SpriteSortMode.Immediate, BlendState.AlphaBlend, SamplerState.LinearClamp,
        DepthStencilState.Default, RasterizerState.CullNone, null, Main.GameViewMatrix.ZoomMatrix); // (2)

    var deathShader = GameShaders.Misc["ExampleMod:DeathAnimation"];
    deathShader.UseOpacity(1f);
    if (NPC.ai[3] > 30f)
        deathShader.UseOpacity(1f - (NPC.ai[3] - 30f) / 150f); // (3)
    deathShader.Apply(null); // (4)
    return true;
}

public override void PostDraw(SpriteBatch spriteBatch, Vector2 screenPos, Color drawColor)
{
    Main.spriteBatch.End(); // (5)
    Main.spriteBatch.Begin(SpriteSortMode.Deferred, BlendState.AlphaBlend, Main.DefaultSamplerState,
        DepthStencilState.None, RasterizerState.CullCounterClockwise, null, Main.GameViewMatrix.TransformationMatrix);
}
```

</details>
<!-- /shot -->

The shader is registered once, with a noise image from the game as its second
texture, `uImage1` **(1)**. To draw the NPC with it, `PreDraw` restarts the
batch in `Immediate` mode **(2)**, sets the opacity that drives the effect
**(3)** and applies the shader **(4)**; then the game draws the NPC as usual.
`PostDraw` ends that batch **(5)**, which also takes the shader off, so the next
NPC is drawn normally. The effect erases each pixel where the noise is brighter
than `uOpacity` and paints a pink edge just below it, so as the opacity falls
the NPC comes apart:

<p align="center"><img src="images/game/sprite-shader-dissolve.webp" alt="The Example Death Animation NPC in three stages of dissolving, with holes and pink edges growing until little is left" width="620"></p>

<p align="center"><sub>The Example Death Animation dissolving.</sub></p>

On the phone `Apply()` only marks the pass, and the batch takes it while it is
in `Immediate` mode. A pass applied in a `Deferred` batch is ignored; use
`Begin(..., effect, ...)` there instead.

### Can I use the `Effect` directly?

Yes, in the ways tModLoader code does: pick a technique and a pass by name, set
the parameters, and begin the batch with the effect or apply a pass in an
`Immediate` batch.

<!-- shot name="sprite-shader-effect" title="Drawing with an Effect" -->
<p align="center"><img src="images/code/sprite-shader-effect.png" alt="Code: Drawing with an Effect" width="966"></p>

<details>
<summary>Copy this code</summary>

```csharp
Effect effect = Mod.Assets.Request<Effect>("Assets/Effects/MyEffect").Value;

effect.CurrentTechnique = effect.Techniques["Glow"]; // (1)
effect.Parameters["uColor"].SetValue(new Vector3(0.4f, 0.8f, 1f)); // (2)
effect.Parameters["uImage1"].SetValue(ModContent.Request<Texture2D>("MyMod/Assets/Noise").Value); // (3)

Main.spriteBatch.Begin(SpriteSortMode.Immediate, BlendState.AlphaBlend, SamplerState.PointClamp,
    DepthStencilState.None, RasterizerState.CullNone, effect, Main.GameViewMatrix.TransformationMatrix);
effect.CurrentTechnique.Passes["Pulse"].Apply(); // (4)
Main.spriteBatch.Draw(texture, position, Color.White);
Main.spriteBatch.End();
```

</details>
<!-- /shot -->

Every technique and pass of the `.fxc` is there, by name or by index, and
`CurrentTechnique` starts as the first one **(1)**. `SetValue` takes `float`,
`int`, `bool` and `Vector2`/`3`/`4` **(2)**. A texture set on `uImage1`,
`uImage2` or `uImage3` **(3)** is used for that effect until you set another
one, or `default(Texture2D)` to go back to the one in
`GraphicsDevice.Textures[1..3]` (what `UseImage1` and `UseImage2` set). Without
the `Apply()` **(4)**, `Begin` draws with pass 0 of the current technique.

The values a draw gets are the ones set when the batch sends it to the screen.
In `Immediate` mode that is the `Draw` call itself, so changing a parameter
between two draws gives each its own value, as on PC. In `Deferred` mode it is
`End()`, so every draw of the batch gets the last values.

### What does the shader receive?

| Input | On the phone |
|---|---|
| `uImage0` | The sprite, as the game draws it (atlases, palette textures, split alpha), premultiplied |
| `uImage1` | The texture set with `Parameters["uImage1"].SetValue`, otherwise `UseImage1`/`UseImage` (`GraphicsDevice.Textures[1]`), read as stored |
| `uImage2`, `uImage3` | The texture set with `SetValue`, otherwise `GraphicsDevice.Textures[2]`/`[3]` (`UseImage2` sets the first). Read as stored, with linear filtering and repeat |
| `TEXCOORD0` | The texture coordinates, (0, 0) at the top-left |
| `COLOR0` | The color passed to `Draw` |
| `VPOS` | The pixel's position in the game's screen size (`Main.screenWidth` × `Main.screenHeight`), (0, 0) at the top-left |
| Parameters | `float`, `int`, `bool`, `Vector2/3/4`. `int` and `bool` also work as loop counts and branch conditions in `ps_3_0`. `ArmorShaderData` and `MiscShaderData` fill theirs as in tModLoader |

### Why does a sprite skip its first frame?

The game draws `uImage0` and `uImage1` itself, but no game material takes a
third or fourth texture, so Bunny Loader binds `uImage2` and `uImage3` on its
own. It needs to know where the game keeps each texture on the graphics card,
and it learns that by having the game draw the sprite once with that texture:
the first frame a texture is used as `uImage2` or `uImage3`, the sprite is not
drawn. Every later frame is normal.

`uImage1`, `uImage2` and `uImage3` read the texture as it is stored, so use
images with plain colors (a mod's own PNG, or noise and gradient textures): a
game texture kept as a palette arrives as palette indices. Only `uImage0`, the
sprite, is rebuilt from its palette.

### Does a shader cost much?

Little, measured on the emulator. Drawing 200 sprites in an `Immediate` batch
with a parameter change and an `Apply()` before each one took about 0.8 ms of
the game thread per frame, against 0.2 ms for the same sprites without a
shader, and about 3 µs per sprite on the render thread. `Begin(..., effect, ...)`
in a `Deferred` batch draws all sprites of one texture at once and costs about
the same as no shader. The game's other draws are checked in about 0.1 µs each.
So prefer `Begin` with the effect when many sprites share the same values, and
keep `Immediate` with `Apply()` for when each sprite needs its own.

### What does not work?

Matrices and arrays reaching a sprite's pixel shader (the game's parameters
hold 4 floats; a matrix set with `SetValue` is used by
[primitives](#primitives-trails-beams-and-custom-shapes) as the vertex
transform), your own vertex shader on sprites (the game's is used), passes that
pick their shader through a preshader, and `.xnb` effects. The game's own effects are not assets on mobile, so
`Request<Effect>("Terraria/...")` throws; `Main.PixelShaderRef` is there for
the game's dye shaders. Screen shaders go through an
[`FxcScreenEffect`](Screen-Effects#can-i-use-a-compiled-hlsl-effect-fxc), not
`ScreenShaderData`.

## A mod's own font

tModLoader requests a `DynamicSpriteFont`; on mobile the game's font class is
`SpriteFont`, and that is what a C# mod requests:

```csharp
using Microsoft.Xna.Framework.Graphics;

SpriteFont font = ModContent.Request<SpriteFont>("MyMod/Assets/Fonts/MyFont").Value;
Utils.DrawBorderStringFourWay(spriteBatch, font, "CPM", x, y, Color.Gold, Color.Black, Vector2.Zero, 0.9f);
```

- The file is a `blfont/1` JSON with its pages (`MyFont.json` and
  `MyFont.0.png`), anywhere in the mod; `Assets/Fonts` is the convention. Build
  it from a `.ttf` with the measurements of a game font:

  ```powershell
  python tools/mods/fonts.py ttf "MyFont.ttf" --only Mouse_Text --name MyFont --out "MyMod/Assets/Fonts"
  ```

- `Value` is a game `SpriteFont`: it works with `SpriteBatch.DrawString`,
  `Utils.DrawBorderString*`, `MeasureString` and the UI elements.
- It starts as a copy of the game's `MouseText`, so characters the file lacks
  use the game's letters, and it keeps the file's `lineSpacing` and `spacing`.
- It loads on the game thread once the content is ready: `PostSetupContent`, a
  UI built there, or a hook. Earlier, `Value` throws.
- The same file gives the same asset (`Mod.Assets.Request<SpriteFont>` too);
  `ModContent.HasAsset` finds fonts; a missing file throws
  `FileNotFoundException`.
- Font packs change the game's fonts, not the copies mods made.
- The game's fonts by name: `ModContent.Request<SpriteFont>("Terraria/Fonts/Mouse_Text")`
  (also `Item_Stack` and `Death_Text`) is the same asset as
  `FontAssets.MouseText`.

The Example Mod draws the "CPM" label of its coins panel (`/coins`) with New
Rocker: [`ExampleCoinsUI.cs`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/samples/ExampleMod/Common/UI/ExampleCoinsUI/ExampleCoinsUI.cs)
and [`Assets/Fonts`](https://github.com/JonataOliveiraa/Bunny-Loader/tree/main/samples/ExampleMod/Assets/Fonts).

## Textures made in code

`new Texture2D`, `SetData`, `GetData` and `Texture2D.FromStream` work as in
tModLoader:

```csharp
using Microsoft.Xna.Framework.Graphics;

var texture = new Texture2D(Main.graphics.GraphicsDevice, 16, 16);
var pixels = new Color[16 * 16];
for (int i = 0; i < pixels.Length; i++) pixels[i] = new Color(i * 4 % 256, 64, 200);
texture.SetData(pixels);

var row = new Color[16];
texture.GetData(0, new Rectangle(0, 3, 16, 1), row, 0, 16);

Texture2D image = Texture2D.FromStream(Main.graphics.GraphicsDevice, File.OpenRead(path));
```

- `SetData` and `GetData` take `Color[]`, `uint[]`, `byte[]` or any 4-byte
  pixel data, the whole texture or a `Rectangle`, with `startIndex` and
  `elementCount`. Row 0 is the top, as in XNA. Only level 0 exists.
- They work on textures that hold their own pixels: the ones made with
  `new Texture2D`, `Texture2D.FromStream`, and a mod's own images
  (`ModContent.Request<Texture2D>("MyMod/...").Value`). The game's own textures
  are atlases or palettes on mobile, and render targets live on the GPU, so
  those throw `NotSupportedException`.
- `new Texture2D` only makes `SurfaceFormat.Color`. `FromStream` reads PNG.
- They run on the game thread (`SetStaticDefaults`, hooks, drawing). While the
  mod loads they throw `InvalidOperationException`.
- A texture made in code lives until the game closes. Make it once and keep it
  in a field.
- Cost on MuMu: `SetData` of a 64x64 texture is ~85 µs and `GetData` ~55 µs,
  ~300 µs each at 256x256. Writing every frame is fine for small textures.
- A mod image changed with `SetData` changes for everyone that draws it, as in
  tModLoader.

## Primitives: trails, beams and custom shapes

`GraphicsDevice.DrawUserPrimitives`, `DrawUserIndexedPrimitives`,
`DrawPrimitives` and `DrawIndexedPrimitives` work as in tModLoader, with
`BasicEffect` or a mod's own `.fxc` effect:

```csharp
using Microsoft.Xna.Framework.Graphics;

BasicEffect effect = new(Main.instance.GraphicsDevice)
{
    VertexColorEnabled = true,
    TextureEnabled = true,
    Texture = ModContent.Request<Texture2D>("MyMod/Assets/Trail").Value,
};

effect.World = Matrix.CreateTranslation(-Main.screenPosition.X, -Main.screenPosition.Y, 0);
effect.View = Main.GameViewMatrix.TransformationMatrix;
effect.Projection = Matrix.CreateOrthographicOffCenter(0, Main.screenWidth, Main.screenHeight, 0, -1, 1);

foreach (EffectPass pass in effect.CurrentTechnique.Passes)
{
    pass.Apply();
    Main.instance.GraphicsDevice.DrawUserIndexedPrimitives(PrimitiveType.TriangleList, vertices, 0, vertices.Length, indices, 0, indices.Length / 3);
}
```

- The vertex types are FNA's: `VertexPositionColor`, `VertexPositionColorTexture`,
  `VertexPositionTexture`, `VertexPositionNormalTexture`, or a struct of your own
  with a `VertexDeclaration`. Position, color and texture coordinate 0 are read.
- `TriangleList`, `TriangleStrip`, `LineList` and `LineStrip` work (lines are
  1 pixel wide). `PointListEXT` throws `NotSupportedException`.
- `BasicEffect` covers 2D drawing: `World`, `View`, `Projection`,
  `DiffuseColor`, `EmissiveColor`, `Alpha`, `VertexColorEnabled`,
  `TextureEnabled` and `Texture`. `LightingEnabled` and `FogEnabled` keep their
  values but are not drawn (a warning is logged once).
- A `MiscShaderData` with `UseProjectionMatrix(true)` works as on PC: put the
  vertices in screen space (`position - Main.screenPosition`) and call
  `shader.Apply()`. `Main.GameViewMatrix.NormalizedTransformationMatrix` gives
  the same matrix if you set it yourself.
- `GraphicsDevice.BlendState` applies as on PC: set `BlendState.Additive` on
  the device before drawing for a glowing trail, and put back
  `BlendState.AlphaBlend` after. It works with `BasicEffect` and with a mod's
  `.fxc`; with one of the game's own shaders the trail keeps that shader's
  blending. `SamplerStates` and `RasterizerState` do not change primitives.
- With a mod's `.fxc` effect, set the matrix with
  `effect.Parameters["uWorldViewProjection"].SetValue(matrix)` (any name works
  when the effect has one 4x4 matrix) and bind the texture with
  `Main.instance.GraphicsDevice.Textures[0] = texture`. The pixel shader runs as
  written. The vertex shader is replaced by that one matrix product, so a vertex
  shader that does more than that, or a pixel shader that reads `TEXCOORD0.z`,
  does not draw the same.
- Apply a pass before drawing. Drawing with nothing applied throws
  `InvalidOperationException` (on mobile it would crash the game).
- Each draw is one game mesh, like a vanilla trail. Draw a whole trail in one
  call rather than one call per segment.

The test pack [`tests/graphics/prim`](https://github.com/JonataOliveiraa/Bunny-Loader/tree/main/tests/graphics/prim)
draws each case.

<!-- nav -->

---

<p align="center"><a href="Drawing">← Drawing</a> &nbsp;·&nbsp; <a href="XNA-and-FNA">XNA and FNA on mobile →</a></p>
<!-- /nav -->
