Locations can be loaded via the `/location/<locationName>` route, where `locationName` is the name of the location. By default, the location `test` is seeded.

Navigating to `/editor` or `/editor/projects` will show you the projects page, where you can add new scenes and locations. Opening a scene or creating a new one will route you to `/editor/projects/<sceneId>` where the scene editor will load. Saving a scene with Ctrl+S or in the top left hamburger menu. Scenes can be imported from / exported to a `*.world` file to transfer scenes between deployments. This can be found in the same top left menu.

Addding a new location is done from the same `/editor/projects` route, click on `locations` on the left, then `create new location`.