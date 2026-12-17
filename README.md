# STEM for FEM · Can yesterday’s answer label a blank canvas?

**Reference solution** · [Workshop demonstration](https://github.com/thechenyuzhang/stem4fem-live-demo) · [Two-stroke exercise](https://github.com/thechenyuzhang/ml5-exploration)

Draw a circle, release the mouse and immediately clear the canvas. A classifier running in the background can return a correct label for an image the learner no longer sees. The sketch treats clearing the picture as a change to the pending prediction as well.

How does a sketch turn into a prediction? This completed exercise separates a React page from a small p5.js drawing loop. Follow [public/sketch.js](public/sketch.js) to see the entire path without navigating a component tree.

| Stage | What to notice |
| --- | --- |
| Preload | ml5 loads DoodleNet. The repository contains no training pipeline. |
| Draw | The current and previous pointer positions form one segment of a 15-pixel stroke. |
| Release | The classifier sees the full 300 × 300 canvas. Its first result supplies the label and confidence. |
| Clear | The background and output reset together. An older callback can no longer label a blank canvas. |

## A trace to predict before reading the solution

1. Start request A and draw another stroke. Request B starts.
2. Return B with the simulated score `0.854`. The displayed value should be `0.85`.
3. Clear the canvas and let A return. Both the label and score should remain empty.

The distinction is between the order in which a learner draws and the order in which a service replies. A convincing classroom demo needs to respect the former.

<details>
<summary>Check the sketch without a network connection and run the original UI</summary>

## Check the logic before loading a model

Run `node check-sketch.cjs`. A simulated result of `sun` with score `0.854` should appear as `0.85`. The check also sends an empty result and returns callbacks out of order. It needs no model, packages or network.

For the original interface use Yarn Classic, `yarn install --frozen-lockfile` and `yarn start` in a compatible React Scripts 4 environment. [The page](public/index.html) loads p5.js and the callback-based ml5 library from CDNs. The model and remote logo need connectivity. A high confidence value for one drawing cannot establish accuracy across sketches.

Compare the [live workshop version](https://github.com/thechenyuzhang/stem4fem-live-demo) for a short demonstration sequence.

</details>
