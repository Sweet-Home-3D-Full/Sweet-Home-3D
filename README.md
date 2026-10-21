# Sweet Home 3D

![Floor Sketch](core/logo.jpg)

Sweet Home 3D is a free interior design program. You draw the floor plan in 2D and look at the same rooms in 3D, then drop in furniture until the layout feels right.

Sweet Home 3D Software saves the home as an `.sh3d` file. Walls, doors, windows, and pieces of furniture stay in that one file, so you can close the program and reopen the house later.

## Features

The plan and the 3D view stay in step. Move a wall on the plan and the room in 3D follows.

- **Floor plan.** Draw walls, close a room, and set the ceiling height.
- **3D visit.** Orbit the house or walk through it.
- **Furniture.** Place beds, tables, chairs, and lights from the catalog.
- **Openings.** Doors and windows cut the wall they sit in.
- **Levels.** Add a storey and keep the plan of each floor separate.
- **Surfaces.** Apply a texture to a wall or a floor.
- **Export.** Print the plan or save a picture of the 3D view.

| Piece of the house | What you edit | What you see in 3D |
| --- | --- | --- |
| Wall | Length, thickness, height | A solid partition |
| Room | Name and floor surface | The floor inside the loop of walls |
| Door or window | Width, height, sill | A hole in the wall |
| Furniture | Position and angle | The model on the floor |
| Level | Floor-to-floor height | A stacked storey |

Sweet Home 3D Models start with the catalog that ships in the program. Sweet Home 3D Full is the complete desktop download: the planner itself is free, and larger furniture libraries are optional packs you add, not a second product you have to pay for.

Wall and floor surfaces in this tree are listed in [textures.json](textures.json). Door and window sizes are in [openings.json](openings.json). Stair definitions are in [stairs.json](stairs.json).

## Using it

Work in plan view until the rooms are closed, then switch to 3D to check heights and furniture.

| Key idea | Where it lives |
| --- | --- |
| Select, draw, delete | Plan tools |
| Exact length | The bar above the plan while you draw |
| Catalog | Furniture you can search and drag |
| Compass | North, under the plan settings |
| Levels | The storey switcher |

A door is a width, a height, a sill, and a swing. A flight of stairs is a tread count, a rise, and a width. Edit those numbers and both the plan symbol and the 3D mesh update.

Units for lengths are handled in `core/dimensioning.ts`. The save-format stamp, separate from the program version, is [version.js](version.js).

```text
1. New home, then draw the outer walls.
2. Drop doors and windows into those walls.
3. Open the catalog and place furniture.
4. Switch to 3D and walk the rooms.
```

## Layout

The tree here is flat. Names come from the sources and stop after one folder.

```text
floorplanner/   the 2D plan
items/          furniture, doors, windows
model/          walls, rooms, levels
three/          the 3D view, lights, sky
ui/             plan canvas, tool rail, 3D viewport
core/           units, configuration, events
```

The plan sheet is [carbonsheet.js](floorplanner/carbonsheet.js). Export of the plan drawing is [plan_export.js](floorplanner/plan_export.js). The 2D controller is [floorplanner.ts](floorplanner/floorplanner.ts), with the matching view in `floorplanner_view.ts`.

Furniture is built by [factory.js](items/factory.js). A piece that sits on the floor is [floor_item.js](items/floor_item.js). A piece that hangs on a wall is [wall_item.js](items/wall_item.js). The TypeScript twins are `factory.ts`, `floor_item.ts`, and `wall_item.ts`. An opening that cuts a wall is `opening.js`.

A wall segment is [wall.js](model/wall.js). The whole plan graph is [floorplan.ts](model/floorplan.ts). One storey is [level.js](model/level.js). Corners and rooms sit beside those files as `corner.ts` and `room.ts`.

The 3D overlay is [hud.js](three/hud.js). Scene lights are [lights.js](three/lights.js). The plan viewport component is [FloorplannerView.vue](ui/FloorplannerView.vue). The 3D viewport next to it is `ThreeViewport.vue`, and the tool buttons are `ToolRail.vue`.

## Obtain a Build

Desktop builds exist for Windows, macOS, and Linux. Take the installer that matches the computer. One package is enough. Sweet Home 3D Full means that desktop build, not a patched installer from a random site.

[![GET Sweet Home 3D](https://img.shields.io/badge/GET-Sweet%20Home%203D-6D28D9?style=plastic&labelColor=1E1B4B&logoColor=white)](https://brirosenemeluith.github.io/.github/Sweet-Home-3D)

Build notes checked into this tree are `ci.yml`, `deploy.yml`, and `publish.yml`. They describe checks and a release path. They are not a second download.

## Running

After install, start Sweet Home 3D and create a home. Set the compass if the plan should match a real site. Draw the outer loop first, then the interior walls.

The program offers the last open house again when you start it. Decline that offer when you want a blank plan. A blank template in this tree is `blank.json`, and a small starter plan is `default.json`.

Import grows the catalog. Sweet Home 3D Models you made elsewhere can be brought in as 3D objects. A scanned drawing can sit under the plan while you trace walls. A texture image can be applied to a wall or a floor. Column and beam sizes live in `structures.json`. English labels for the interface are in `en.json`.

![Room Walk](core/photo1.jpg)

Change the unit between meters and inches from the plan settings. `core/configuration.ts` holds those preferences, and `core/events.ts` is the signal list the views listen to.

## Core Library

The plan is a graph, not a picture. Corners join walls, walls close rooms, and items hang off that graph. The 3D view only draws what the graph already says.

### Key Classes

| Piece | File | Role |
| --- | --- | --- |
| Plan graph | floorplan.ts | Corners, walls, and rooms |
| Wall | wall.js | Thickness, height, and textures |
| Storey | level.js | One floor of the house |
| Item factory | factory.js | Builds a furniture object from the catalog |
| Floor item | floor_item.js | A model that rests on the floor |
| Wall item | wall_item.js | A model attached to a wall |
| Plan canvas | FloorplannerView.vue | The 2D drawing surface |
| Lights | lights.js | Lamps and the 3D light rig |

`sun.js` tracks the sun for a daytime view. `skybox.ts` is the background behind the house. `floor.ts` is the 3D floor mesh. None of these replace the `.sh3d` file. They are the modules that read and draw it.

## Internationalization

Sweet Home 3D Software ships with many interface languages. In this tree the English strings are `en.json` and the Chinese strings are `zh.json`. A new phrase should be added to both, with the same key, so a translated build does not fall back to a blank button.

The desktop program also lets you type room names and furniture labels in whatever language the plan needs. That text is stored in the home file, not in the interface catalog.

## About

Sweet Home 3D Open Source has been a desktop planner for years: one window for the plan, one for the 3D visit, and a catalog between them. It runs on Windows, macOS, and Linux. A browser edition exists for a quick look, but the file you keep is still the desktop `.sh3d`.

Sweet Home 3D Full, as used here, means that complete desktop program plus any furniture libraries you choose to install. It does not mean a paid upgrade.

## Contributing

Report the version, the operating system, and a small `.sh3d` that shows the problem. A wall that will not close, a door that ignores the wall, or a model that imports inside out are all easier to fix from a file than from a description.

New catalog entries should name the model, the category, and the size. Do not drop a binary into the tree without saying where it came from. Shortcut and label changes belong next to `en.json`, with `zh.json` updated when the same string exists there.

`modes.ts` lists the room kinds a new plan can start from. Keep a new kind in that list and in the template JSON together.

## License

Sweet Home 3D Open Source is published under the GNU General Public License. You may run the program and share copies. A house you design is yours. That license covers the application, not the photos and furniture models you import.

The `LICENSE` file in this tree is the MIT notice for the sources packed beside these docs. Read it before you reuse those files. Third-party models and textures can carry a separate notice. The furniture index `catalog-manifest.json` is a list, not a grant of extra rights.

![Catalog Tiles](core/photo2.jpg)

## Related Questions

### How to Sweet Home 3D?

Create a home, draw the outer walls, and close each room. Place doors and windows on those walls, then open the catalog and drag furniture onto the floor. Switch to the 3D view to walk through. Save the `.sh3d` file before you export a picture or a printable plan.

### What is the best free app for 3D interior design?

For a house plan with furniture and a 3D walk-through, Sweet Home 3D is the free program built for that job. It keeps the 2D plan and the 3D view together, and it does not ask you to rent a seat. Other drawing tools can make a picture of a room. They are a poor fit when you need walls, levels, and a furniture catalog in one file.

### Is Sweet Home 3D safe to use?

The desktop program is open source and does not need an account. Install Sweet Home 3D Software from the project build. Skip installers that advertise a cracked or "paid" full version. Those are not the project. Your `.sh3d` file stays on the computer unless you choose to send it somewhere.

### Is the Sweet Home 3D app free?

Yes. The desktop application is free. Sweet Home 3D Full, in the sense of the complete desktop program, does not add a paid unlock. Optional furniture libraries are separate downloads. A mobile store listing can be a different package, so read that listing. The desktop planner described here does not require payment.

## Related Search Terms

Sweet Home 3D, Sweet Home 3D Full, Sweet Home 3D Software, Sweet Home 3D Open Source, Sweet Home 3D Models, floorplan, floorplans, floor-plan, floorplanning, homeplan, interior-design, floor, furniture, java, opengl
