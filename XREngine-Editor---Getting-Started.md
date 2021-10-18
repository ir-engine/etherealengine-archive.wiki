### Basic Navigation

To move around the viewport in XREngine you will use the the following keys to move around the 3D viewport.

* `W` Key will move your camera forward
* `S` Key will move your camera backward
* `A` Key will move your camera left
* `D` Key will move your camera right

* Click and hold the `right mouse` button then press the `W` `A` `S` or `D` keys to move freely in 3D space.
* Click and hold the `left mouse` button then drag to orbit around your current point in 3D space.
* Press and hold the `left shift` key in addition to the `W` `A` `S` or `D` to move faster.

### Creating your Scene for XREngine in Blender

[TODO: Add videos using Blender 3.0a, it's new Asset Browser, and object placement tools.]
[Example](https://code.blender.org/wp-content/uploads/2021/05/asset_demo_use_fast.mp4)

### Creating a location or project in XREngine
* Go to your project manager at `https://app.theoverlay.io/editor/projects`.
* Click either create new location or create new project.
* Define the settings for the world. Most of these settings can be changed later.
* Save the `SceneID` to your clipboard with Ctrl+C.

### Adding your scene to XREngine
* Export your scene as a .GLB file from your DCC.
* Open the location you made in the browser by going to https://app.theoverlay.io/editor/projects/ and append the `SceneID` after projects.
`For Example: https://app.theoverlay.io/editor/projects/<SceneID>`
* Drag it into the editor viewport or into the editor hierarchy panel.
* Zero out the X, Y, and Z for transforms next to `position`.

### Adding Collision to your Scene.

[TODO: Add blender video about using VHACD with XREngine]
[Example](https://www.youtube.com/watch?v=0OCjRk23RMA)