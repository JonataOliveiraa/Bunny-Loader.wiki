<!-- crumb --><sub>Contributing</sub><!-- /crumb -->

tModLoader mods are written against [FNA](https://fna-xna.github.io/), the
rewrite of Microsoft's XNA that Terraria for PC runs on. Terraria for phones
does not run FNA. This page tells, from the start, how Bunny Loader came to
give mods FNA's API anyway: what we found in the phone game, what we built,
why we chose each way, and the numbers we measured on the way. The page on
[XNA and FNA on mobile](XNA-and-FNA) says what works; this one says how
it got there.

Every number here was measured in the running game. The ones marked
**phone** come from a Samsung Galaxy A15 (SM-A156M), the ones marked
**emulator** from MuMu, which translates ARM code and is several times slower,
so its numbers only compare with each other. The test packs that produced them
are listed at the end, so each table can be run again.

## The starting point

On PC, a mod's `Vector2`, `SpriteBatch` or `Effect` is FNA's code. On the
phone, the game is built on Unity, and its developers wrote their own
`Microsoft.Xna.Framework` on top of it: a `Texture2D` wraps a Unity texture,
`SpriteBatch` builds Unity meshes. That code is compiled to machine code with
the rest of the game, so it cannot be swapped for FNA.

Bunny Loader shows the game's own types to mods ([Under the hood](Under-the-Hood)
explains how), so tModLoader code that only uses what the phone also has
compiles and runs. That leaves two problems:

1. **What the phone lacks, mods cannot use.** A mod that calls
   `new Effect(device, bytes)` or `Texture2D.GetData` stops compiling.
2. **Every call into the game costs a crossing.** Reading a game field is one
   memory read, but calling a game method goes from the .NET runtime into the
   game's native code and back: 80 to 130 ns on the phone for the cheapest
   ones ([Performance](Performance) explains the parts). Plain C# math is a
   few nanoseconds.

To know how big the first problem was, we wrote a tool that compares FNA's
public API, as tModLoader ships it, with the phone game and with Bunny Loader
(`tools/docs/FnaInventory`). Its first run gave:

| | Types | Members missing |
|---|---:|---:|
| Complete in Bunny Loader | 53 | 0 |
| Plain C# in FNA, can be copied | 64 | 552 |
| The game has the type, the member is missing | 36 | 208 |
| Needs new native code | 10 | 164 |
| Belongs to the engine the game owns (window, audio, input) | 107 | 972 |
| **All of FNA** | **270** | **1,896** |

The last row is not a gap: the game already owns the window, the game loop and
the sound, and a mod does not create them. The other rows are the work this
page describes.

## Shaders: what tModLoader really loads

Shaders looked impossible at first. The phone draws with Unity materials, has
no shader compiler, and an `.fx` file needs Microsoft's compiler. Reading how
tModLoader loads an effect changed the question: mods ship `.fxc` files, the
**compiled** output of `fxc /T fx_2_0`, and FNA hands those bytes to
[MojoShader](https://github.com/icculus/mojoshader), a small library that
turns Direct3D 9 bytecode into OpenGL code. MojoShader is C and builds for
Android, so we put it in the app and translate each `.fxc` on
the phone.

Screen effects came first, drawn by our own OpenGL pass. Sprite shaders
(dyes, `MiscShaderData`, `Begin(effect)`) were harder: the phone turns a batch
into a Unity mesh and picks a Unity material per pass. The answer was to give
the batch a marker material and swap in our program when the game draws it.
The first version read OpenGL state on every marked draw, and that was slow;
keeping the values from hooks on the OpenGL calls fixed it (**emulator**, 200
sprites):

| Case | Before | After |
|---|---:|---:|
| Frame with 200 sprites, `Immediate`, `Apply()` per sprite | 77-84 ms | 16.7-16.9 ms |
| Cost per marked draw | 350-390 µs | 2.6-2.7 µs |
| Check per game draw, no shader involved | 15 µs | 0.1 µs |

## Textures, generic methods and primitives

### Textures made in code

The phone's `Texture2D` only has one `SetData`, with no
`GetData`, no `FromStream` and no `Rectangle` overloads, and the game build
removed Unity's `ReadPixels` and render-texture reads. We wrote the missing
methods over a small native part that creates, reads and writes a texture's
own pixels. It works on textures a mod makes or loads; the
game's own textures are atlases and palettes, so reading them throws instead
of returning wrong pixels. `SetData` on a 64x64 texture takes about 85 µs and
`GetData` about 55 µs (**emulator**).

### Generic methods

The game's generic methods (`SelectRandom<T>`, `Request<T>`...) became
callable from C# too. Measuring them showed the gap between a call
into the game and plain C# (**emulator**):

| Case | Time |
|---|---:|
| Any call into the game, generic or not | 316-473 ns |
| `Utils.Clamp` written in C# | 4.8 ns |
| Picking from an array in C# | 53 ns |

### Primitives

On PC, trails are drawn with `DrawUserIndexedPrimitives`. The phone has no
such method: its own trails go through
`GraphicsDevice.DrawGeometry`, which takes ready-made vertices in screen
pixels. So Bunny Loader's `DrawUserPrimitives`, vertex buffers and
`BasicEffect` run the vertex math in C# and hand the result to `DrawGeometry`.
A 60-vertex `DrawUserPrimitives` costs about 8 µs more than the game drawing
the same vertices itself (**emulator**). Drawing with no effect pass bound
crashes the game, because it reads the pass without checking for one, so
Bunny Loader always binds a pass.

## The small gaps

After those three steps the inventory said 56 types complete and 1,876
members missing. The next step took the rest of what FNA has as
plain C#:

- The game's structs (`Point`, `Rectangle`, `Vector3`, `Point16`... 313 of
  them) had no `==` and no `Equals(T)`, so `if (a == b)` did not compile and a
  `Dictionary<Point, T>` compared keys through reflection. The proxy generator
  now gives every struct **value equality**.
- FNA has **constructors and operators** that the phone's structs lack, such
  as `Point + Point`, `new Vector4(Vector3, float)` and `KeyboardState[key]`;
  they are written in C# now. One choice came up here: `new Color(0.5f, ...)`
  gives 128 on the phone and 127 in FNA, and we kept the phone's 128, because
  the game's own colors are built that way.
- The phone has no **collision or curve types** at all (`BoundingBox`,
  `BoundingSphere`, `BoundingFrustum`, `Ray`, `Curve`), so they are FNA's code,
  copied with its license.
- Smaller pieces filled the rest: a `ColorConverter` for mod configs,
  `new Effect(bytes)` with each parameter's type, size and annotations,
  `SaveAsPng`, text drawn from a `StringBuilder`, and the extra
  `SpriteSortMode` values.

### The text that ignored X

The test for those smaller ones drew some text and reported no error, but
the first line was missing from the screenshot: it was drawn at the left edge
of the screen. Drawing the same words at X = 100, 400 and 700
put all three on top of each other, while the longer overload of
`DrawString` put them where asked.

The phone's short `DrawString(font, text, position, color)` is a separate
loop in the game, not a call to the long one, and it never uses
`position.X`. Since the short form is the one most mods use, this was a real
bug for every mod, older than any of this work. The proxy generator learned
to take over a single overload (`!Type.Method(Type,...)` in its list), and
the short form now calls the long one, the way FNA's does:

<p align="center"><img src="images/game/fna-drawstring.webp" alt="Test text on the phone: three lines drawn from a StringBuilder, the words Texture, BackToFront and FrontToBack, and short 100, short 400 and short 700 at three different places along the same line" width="620"></p>

## The SpriteBatch matrix

Mods pass a matrix to `SpriteBatch.Begin` to scale, rotate or move what they
draw. Reading the phone's `Begin` showed it keeps only whether a matrix was
given and never uses it. The reason is that the phone zooms by changing the
size of the virtual screen, so every matrix the game itself passes is the
identity.

Bunny Loader now applies the matrix itself. When the batch ends, before the
game draws it, it moves the four corners of every sprite the mod queued
(in `Immediate` mode, the one sprite about to be drawn). Matrices the game
hands out (`TransformationMatrix`, `ZoomMatrix`, `UIScaleMatrix`) are left
alone, since applying them would move vanilla drawing. Two limits remain: an
effect's own vertex shader does not see the matrix, and a flush in the middle
of a batch draws the sprites before it unmoved.

The test draws colored squares through known matrices and checks the
screenshot pixel by pixel: red scaled by 2, green moved, blue turned by 90
degrees, yellow in `Immediate`, cyan with `SpriteSortMode.Texture`, orange in
a batch ended by the game's own `End`, and magenta through
`TransformationMatrix`, which must not move:

<p align="center"><img src="images/game/fna-batch-matrix.webp" alt="Phone screenshot with seven colored squares placed by different SpriteBatch matrices over the game world" width="620"></p>

The pixel check failed at first even though the squares were right. The
phone's interface does not cover the whole screen: it starts at the edge of
the safe area, so interface x = 0 is not pixel 0 (on this phone the interface
runs from -27 to 936 in its own units). The test now writes down the
interface's rectangle on the physical screen, and all 13 checks pass.

### What the matrix costs

A second round of tests drew in volume and timed it (**phone**, per unit):

| Case | No matrix | Mod's matrix |
|---|---:|---:|
| Sprite in a `Deferred` batch of 1,000 | 306-341 ns | 342-362 ns |
| Sprite in an `Immediate` batch of 200 | 785 ns | 1,722-1,761 ns |
| 23-letter string in a `Deferred` batch | 2,566-2,611 ns | 3,451-3,460 ns |

In `Deferred` the matrix adds about 35 ns per sprite, since the corners are
moved once when the batch ends. In `Immediate` the game draws each sprite on
its own, so Bunny Loader stepped in once per sprite through a C# hook, and
entering C# from the game was most of that microsecond. The corners are now
moved by native code inside the game's own `End` and `DrawImmediateBatch`,
which never enters C#; C# only hands it the matrix when the batch begins. The
extra cost per unit, matrix minus no matrix in the same run (**emulator**):

| Case | C# hook | Native |
|---|---:|---:|
| Sprite in an `Immediate` batch | 1,041-1,066 ns | 139-140 ns |
| 23-letter string in a `Deferred` batch | 664-692 ns | 265-293 ns |
| `Begin` + `End` of a batch with a matrix | 1,215 ns | 778-867 ns |

The same round found a wrong restart. Bunny Loader sometimes ends and begins a
batch again around NPC drawing, and it used to take the matrix for the new
batch from a field the game never writes, which could still hold the last
mod's matrix. A restart now keeps a mod's matrix only while that mod's batch
is open, and the test checks a square drawn after a restart stays in place.
With the new cases, the test checks 21 cells.

## Measuring the layer

With the gaps closed, we measured what the layer costs. The pack
`perf/fna` runs one case per frame in the world, repeats each until it takes
about 2 ms, keeps the best of five rounds, and puts each case next to plain
C# doing the same thing (**phone**):

| Case | Before | After |
|---|---:|---:|
| `Vector2.Zero` / `Vector2.One` | 80 / 84 ns | 3.6 / 5.2 ns |
| `Matrix.Identity` | 128 ns | 9 ns |
| `Matrix a - b` | 167 ns | 82 ns |
| `Point.GetHashCode()` | 16 ns | 6.8 ns |
| `Dictionary<Point>` lookup | 67 ns | 52 ns |
| `BoundingSphere.Contains(BoundingBox)` | 242 ns, 128 bytes | 95 ns, 0 bytes |
| `effect.Parameters["uColor"]` | 671 ns, 112 bytes | 322 ns, 0 bytes |
| `SaveAsPng`, 256x256 | 20.3 ms | 11.3 ms |
| `Begin` + `End` with a mod's matrix | 4,139 ns | 2,132 ns |

In the first rows, `Vector2.Zero`, a constant, cost as much as a call into
the game, because it was one: the game's XNA makes these static properties,
so every read crossed into the game. They are C# values now.

Three other ideas were measured and left as they were:

- The proxies give the game's structs an explicit memory layout, and we
  suspected it slowed .NET down. A copy of `Vector2` with the normal layout
  measured the same: 14.3 against 14.5 ns per `+`.
- `Matrix * Matrix` takes 129 ns with the 64-byte matrices passed by value and
  77 ns passed by reference. FNA's operators take them by value, so ours do
  too.
- Moving one line made the `Begin` without a matrix 150 ns slower. Reading
  `GameNullable<T>.Value` inside it, even on a path that never ran, cost that
  much under the phone's .NET runtime; putting the line back where it was
  undid it.

## XNA math in C#

The measurements show that the cost of the layer was the crossing, not the
C#. The game's `Vector2.Distance`, `v.Length()`,
`MathHelper.Lerp` or `rect.Intersects` each cross into the game for a few
multiplications. So Bunny Loader now carries its own C# copy of the XNA math:
162 members of `Vector2`, `Vector3`, `Vector4`, `Matrix`, `Quaternion`,
`Plane`, `MathHelper`, `Rectangle` and `Color`, from FNA's code. A script
extracts FNA's methods, and the proxy generator hands each overload to the C#
version (the `ref`/`out` overloads stay the game's).

### Checking it against the game

The pack `loader/xnamath` runs every one of them
against the game's own version on 300 random inputs plus the edge cases (a
zero vector, a zero quaternion, empty rectangles, angles of ±π). 132 of 154
matched on the first run. The other 22 were not mistakes in the copy: they
showed where the phone's own XNA is not XNA.

- **Eleven of them do not exist on the phone**: they throw
  `NotImplementedException`: `Transform` by a `Quaternion` (five overloads),
  `Matrix.Lerp`, `Matrix.CreateFromAxisAngle`, `Matrix.CreatePerspective`,
  `Matrix.CreatePerspectiveOffCenter` and `Plane.Transform` (two). With the
  C# copy they work; the test checks them against an equivalent path the game
  does have, such as a `Transform` by the quaternion's matrix.
- **Nine give other answers than XNA and FNA**: `CreateRotationY` turns the
  other way; `Clamp` with `min` above `max` returns `max` (FNA returns `min`);
  `WrapAngle(-π)` returns `-π` (FNA: `π`); `Rectangle.Intersects` and
  `Rectangle.Intersect` count a zero-height rectangle that only touches the
  other one; `Matrix.Divide` multiplies by the inverse instead of dividing
  element by element; `Quaternion.Concatenate` multiplies in another order;
  `Color.Multiply` with a negative scale lets the byte wrap instead of
  clamping it; and `Color.Lerp` rounds where FNA truncates.
- **One goes the other way**: the phone's `CreateShadow` normalizes the
  plane first, and FNA's does not.
- **One differed only in precision**: on badly conditioned matrices,
  `Matrix.Invert` differed in the fourth digit, because FNA computes it in
  double precision.

We chose **FNA's answer** in all of them, because tModLoader runs on FNA: a
mod tested on PC gets the same results here. The list is kept in
[XNA and FNA on mobile](XNA-and-FNA). With those cases checked against FNA's
behavior, the test passes 160 of 160.

### The speed

Game against C#, on the **phone**:

| Case | Game | C# |
|---|---:|---:|
| `Vector2.Distance(a, b)` | 99 ns | 39 ns |
| `v.Length()` | 88 ns | 22 ns |
| `Vector2.Normalize(v)` | 85 ns | 42 ns |
| `Vector2.Lerp(a, b, t)` | 93 ns | 27 ns |
| `Vector2.Transform(v, matrix)` | 99 ns | 37 ns |
| `MathHelper.Clamp` / `MathHelper.Lerp` | 86 / 92 ns | 9 / 6.5 ns |
| `rect.Intersects(other)` | 104 ns | 13 ns |
| `rect.Center` + `rect.Bottom` | 160 ns | 12 ns |
| `Color.Lerp` | 141 ns | 51 ns |
| `Matrix.CreateRotationZ` | 136 ns | 124 ns |

The last row barely moves because FNA computes the sine and cosine in double
precision, which is most of its time on either side.

## Where it stands

The inventory at its first run and now:

| | First run | Now |
|---|---:|---:|
| FNA types complete in Bunny Loader | 53 | 79 |
| Members missing (all kinds) | 1,896 | 1,461 |
| Of those, plain C# that could be copied | 552 | 168 |

And the tests that guard it, all run on the phone:

| Pack | What it checks | Result |
|---|---|---|
| `loader/fnagaps` | Equality, hashes, constructors, operators, collision math, effects, `SaveAsPng`, text, sort modes | 27/27 |
| `graphics/batchmatrix` | The `Begin` matrix, read from a screenshot | 21 cells |
| `loader/xnamath` | Each C# math member against the game's | 160/160 |
| `perf/fna` | Nanoseconds and bytes per operation | 95 cases |
| `graphics/prim`, `graphics/spritefx`, `graphics/fxc`, `graphics/texdata` | Primitives, sprite shaders, `.fxc`, textures in code | 16, 14, 18, 19 |

Four parts of FNA's drawing API are not in Bunny Loader: drawing into a
`RenderTarget2D` and reading it back (the parts of Unity it needs were removed
from the game), an effect's own vertex shader (vertices are transformed in C#
instead), `SaveAsJpeg`, and the `Elements` of array parameters.

## Running it yourself

The packs live in `tests/<area>/<pack>`, with their source in `src/`:

1. Build one: `tests/build-cs.sh loader/xnamath`.
2. Run it on a phone connected by USB:
   `PLAYER=<character> QWORLD=<world> tests/run-phone.sh loader/xnamath`,
   then enter the world. The pack logs `csxnamath <case>: ok | FAIL ...` and
   `csxnamath END pass=N fail=M`; read them with
   `adb logcat -d -s BunnyLoader:I`.
3. The packs that check pictures have a `screen.py` next to them that reads a
   screenshot and the log: `python tests/graphics/batchmatrix/screen.py shot.png log.txt`.
4. Afterwards, `tests/run-phone.sh restore <packs>` puts the phone's mods
   and saves back.

The inventory is `dotnet run --project tools/docs/FnaInventory -- .` from the
repository root; it rewrites `docs/historico/inventario-fna.md` and
`tools/docs/FnaInventory/members.txt`. Expect timing cases to move by about
10% between runs, and compare before and after inside the same run when the
difference is small. More about the test tools is in
[Tools and tests](Tools-and-Tests).

<!-- nav -->

---

<p align="center"><a href="CSharp-Hook-Cost">← C# hook cost</a> &nbsp;·&nbsp; <a href="Translating-the-App">Translating the app →</a></p>
<!-- /nav -->
