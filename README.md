# STEM for FEM · DoodleNet reference solution

How does a sketch turn into a prediction? This completed exercise separates a React page from a small p5.js drawing loop. Follow [public/sketch.js](public/sketch.js) to see the entire path without navigating a component tree.

| Stage | What to notice |
| --- | --- |
| Preload | ml5 loads DoodleNet. The repository contains no training pipeline. |
| Draw | The current and previous pointer positions form one segment of a 15-pixel stroke. |
| Release | The classifier sees the full 300 × 300 canvas. Its first result supplies the label and confidence. |
| Clear | The background and output reset together. An older callback can no longer label a blank canvas. |

## Check the logic before loading a model

Run `node check-sketch.cjs`. A simulated result of `sun` with score `0.854` should appear as `0.85`. The check also sends an empty result and returns callbacks out of order. It needs no model, packages or network.

For the original interface use Yarn Classic, `yarn install --frozen-lockfile` and `yarn start` in a compatible React Scripts 4 environment. [The page](public/index.html) loads p5.js and the callback-based ml5 library from CDNs. The model and remote logo need connectivity. A high confidence value for one drawing cannot establish accuracy across sketches.

Compare the [live workshop version](https://github.com/thechenyuzhang/stem4fem-live-demo) for a short demonstration sequence.
