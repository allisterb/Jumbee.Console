# Jumbee.Console Mesh

## About
This is an add-on library for Jumbee.Console that loads 3D models and draws them in the terminal: an orbitable,
lit, textured view of a mesh, rendered off the UI thread.

```csharp
using Jumbee.Console;
using Jumbee.Console.Mesh;

var view = new MeshView(ModelLoader.Load("bunny.obj"));
UI.RegisterHotKey(UI.HotKeys.Char('q'), UI.Stop);
UI.Post(() => UI.SetFocus(view));
await UI.Start(new VerticalStackPanel(view), width: 120, height: 40, fps: 60);
```

That is a complete viewer: three render modes (`v`), a turntable, and a camera framed on the model (arrows orbit,
PgUp/PgDn zoom, Home resets, `q` quits). Press F1 for every key.

## Formats supported
* Wavefront OBJ, with its MTL materials and their PNG or JPEG texture maps
* STL, ASCII and binary
* PLY, ASCII and binary little-endian, with per-face colour

## Features
* `MeshView`: shaded (point light, silhouettes, contact darkening, textures), wireframe (braille) and solid modes
* `MeshInspector`: a ready-made sidebar bound to a view — render settings, model, scale, shear and camera
* `ModelLoadDialog`: loads a folder of models in the background behind a progress modal
* `ISceneSource`, picking and protected input hooks, for hosting your own multi-body scene

## Third-party notices
This package depends on [PngSharp](https://github.com/Zeejfps/PngSharp) (MIT),
[Ply.Net](https://github.com/aardvark-platform/aardvark.algodat) (Apache 2.0) and
[LibJpeg.Net](https://github.com/BitMiracle/libjpeg.net) (BSD-style). An app that ships it ships them too.

This software is based in part on the work of the Independent JPEG Group.

## Getting Started
See [GETTING-STARTED.md](https://github.com/allisterb/Jumbee.Console/blob/master/GETTING-STARTED.md) on the project site, and the project [documentation](https://github.com/allisterb/Jumbee.Console/tree/master/docs).
