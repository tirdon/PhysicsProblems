# Physics Problems

Worked physics problems, animated in Swift compiled to WebAssembly and drawn with WebGPU. The first problem is the period of a simple pendulum: a worked solution, a period calculator, and an animation you can pause, drag, and scrub.

**Live site:** <https://tirdon.github.io/PhysicsProblems/>

## How it works

- `.src/Sources/PhysicsEngine/` is an entity–component–system engine in Swift: entities, components, systems, animations, a timeline, and vector paths.
- `.src/Sources/PhysicsProblems/` builds the scene (for example `Pendulum.swift`) and bridges to the page with [JavaScriptKit](https://github.com/swiftwasm/JavaScriptKit).
- `renderer.js` draws the scene with WebGPU; `timeline.js` is the playback controller.
- `script/` is the generated WebAssembly package (`PhysicsProblems.wasm` and its loader). It is committed so the site can be published without a Swift toolchain.

## Build the WebAssembly

With Swift 6.3 and the matching WebAssembly SDK installed:

```sh
swift package --package-path .src --scratch-path .build \
  --swift-sdk 6.3-RELEASE-wasm32-unknown-wasip1-threads \
  --allow-writing-to-directory script js --use-cdn --output script
```

## Local preview

```sh
bun .src/server.js
```

Open <http://localhost:3000>. The server sends the `Cross-Origin-Opener-Policy` and `Cross-Origin-Embedder-Policy` headers that the threaded build needs for `SharedArrayBuffer`. The animation needs a browser with WebGPU.

## Publishing

`.github/workflows/pages.yml` publishes the site to GitHub Pages on every push to `main`. Enable it once under **Settings → Pages → Build and deployment → Source: GitHub Actions**.

GitHub Pages cannot send custom headers, so `coi-serviceworker.js` adds the cross-origin isolation headers from a service worker. On the first visit the page registers it and reloads once.

## Related sites

The navigation bar and the footer's site links come from the family kit on the main site (`https://thiradonius.web.app/family/family.js`), which reads one registry of sites and frameworks: [MainWebsite `family/registry.js`](https://github.com/tirdon/MainWebsite/blob/main/family/registry.js). To add or rename a site, edit the registry; every page picks it up. The links written into each page are fallbacks that show if the kit cannot be reached.

- [thiradonius.web.app](https://thiradonius.web.app): CV and featured demos
- [Physics Simulations](https://tirdon.github.io/PhysicsSimulations/): interactive simulation lab
- [Physics Tutorials](https://tirdon.github.io/PhysicsTutorials/): the methods behind the simulations
- [Swift Portfolio](https://tirdon.github.io/SwiftPortfolio/)
- [Physica](https://tirdon.github.io/Physica/): the Swift framework for scripted maths animation
