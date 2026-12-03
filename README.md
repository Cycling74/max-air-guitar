# max-air-guitar
Strum on your air guitar in Max. Uses the Vision package for hand tracking and [mi-gen~](http://www.mi-creative.eu/tool_migen.html) for the plucked strings.

## Setup
You'll need Max 9.2 or later with the Vision package installed, which you can get from the Package Manager. After that, simply open the Max project at `max-air-guitar/max-air-guitar.maxproj` and you should be good to go.

The project opens `max-air-guitar-vision.maxpat`, which tracks your hands with `jit.vis.hands` and `jit.vis.gesture`. Move your right hand to strum, and pinch the fingers of your left hand against your thumb to pick chords.

## Legacy jweb implementation
The original version of the patch is still in the project, at `max-air-guitar/patchers/max-air-guitar.maxpat`. Instead of the Vision package, it tracks hands with [MediaPipe](https://developers.google.com/mediapipe) running in a simple webpage hosted in a `jweb` object, and you curl your left fingers to pick chords rather than pinching them. It uses the same mi-gen~ string model as the Vision version. It no longer opens with the project, so open it from the project window.

### Rebuilding the interface
If you'd like to change the behavior of the page, then you'll need to recompile the TypeScript code at [ts/handpose.ts](./ts/handpose.ts). You'll need to run some basic `npm` commands to get set up.

```sh
npm install
npm run pack
```

This will install the MediaPipe dependencies and rebuild the JS bundle.
