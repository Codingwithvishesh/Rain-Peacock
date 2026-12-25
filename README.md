# Rain Peacock

**It rained inside my code. So he started to dance.**

A peacock stands in the monsoon rain. Water beads roll over his folded train, lightning flashes, and 254 long feathers rise and open into a fan. Then he dances: the stems tremble fast while the eyes of the feathers almost hover, just like the train-rattling of a real peacock.

By **Vishesh AI & Code** (Vishesh_Ai_Code) · BUILD BEYOND LIMITS.

## Features

- 254 long feathers. Every one is drawn hair by hair, about 1,100 strokes for a feather with an eye
- More than 8,000 small feathers on the neck, head, back and thighs
- Colours that shift with the viewing angle, inspired by the structural colour of real peacock feathers
- The train folds, rises, opens, trembles and sways, all from formulas
- Rain, splashes, water beads that act like tiny lenses, lightning, and a wet floor with ripples and reflections
- No 3D model files, no image files, no video footage

## Technologies

JavaScript, Three.js, WebGL2 (GLSL shaders) and the Canvas API.

## Dependencies

To watch: nothing to install. You need a current version of Chrome, Edge or Firefox with graphics acceleration turned on.

To change the code: Node.js 18 or newer. `npm install` downloads Three.js and esbuild.

## Installation

Unzip `Rain_Peacock.zip` anywhere.

## Run it

**Easy way:** double-click `index.html`. The finished program is already built in `peacock.js`, so it also works offline.

**After changing the code in `src`:**

```bash
npm install
npm run build
```

Then reload `index.html`. Or run `npm run watch` and open http://localhost:5173

## Controls

| Control | What it does |
|---|---|
| Buttons, or `1` to `4` | Jump to Rain, Wake, Open or Dance |
| Drag | Orbit the camera |
| Scroll | Zoom. Go close to the feathers |
| `Space` | Pause |
| `R` | Start again |

After 19 seconds the camera rests and he keeps dancing. The page has no sound: the music in the reel was made separately.

**Slow computer?** Make the browser window smaller.

## Project structure

```
Rain_Peacock/
├── index.html
├── style.css
├── peacock.js          the finished, built program
├── package.json
├── README.md
└── src/
    ├── main.js         scene, camera and controls
    ├── dance.js        what happens when, and the camera moves
    ├── feather.js      draws a feather and moves the train
    ├── body.js         neck, head, back, legs and small feathers
    ├── weather.js      rain, wet floor and misty light
    ├── finish.js       glow, film colour and grain
    └── shared.js       values and light used everywhere
```

## How it works

1. `drawFeather` paints hundreds of curved hairs on a hidden canvas. It stores no colours, only where the hairs are.
2. The function `plumage` turns a position on the feather into a colour: dark heart, turquoise, bronze, green. How directly you look at a hair changes the colour.
3. `train` decides where every point of every feather is. Two numbers control it: how far the train is raised and how far it is open.
4. The floor draws the scene a second time from below and bends that picture with rain ripples.

## Make it yours

- Colours: the list in `plumage`, in `src/feather.js`
- Number and length of feathers: `rows` in `src/feather.js`
- Timing and camera: `src/dance.js`
- Amount of rain: `n` in `makeRain`, in `src/weather.js`

## Licence note

`peacock.js` contains Three.js, which is published under the MIT licence.
