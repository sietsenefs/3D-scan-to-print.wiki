This is a documentation on what tools you can use for showing 3D models on the web.

<h2>Model viewer</h2>
Model viewer is a tool developed by google to load and show 3d models in web applications.

_Model viewer works with all popular modern browsers and all you need to run it is a simple html5 server._<br>
_this installation is based on the V1.2.1 of model viewer but will most likely work on future versions._

It is a very easy to use tool, a comprehensive guide on how to use it can be found [[here|https://codelabs.developers.google.com/codelabs/model-viewer/index.html?index=..%2F..index#0]] and all the attributes and properties can be found [[here|https://modelviewer.dev/]].


<h3>Adding the model viewer to a website</h3>

* To add the model viewer tool to a site add the following to the head component of your website.<br>
<em>(add both to add support for all browsers)</em>

`<!-- Loads <model-viewer> for modern browsers: -->`<br>
`<script type="module" src="https://unpkg.com/@google/model-viewer/dist/model-viewer.js"></script>`

`<!-- Loads <model-viewer> for old browsers like IE11: -->`<br>
`<script nomodule src="https://unpkg.com/@google/model-viewer/dist/model-viewer-legacy.js"></script>`

_And the following to maximize compatibility._

`<!-- The following libraries and polyfills are recommended to maximize browser support -->`<br>
`<!-- NOTE: you must adjust the paths as appropriate for your project -->`
    
`<!-- 🚨 REQUIRED: Web Components polyfill to support Edge and Firefox < 63 -->`
`<script src="https://unpkg.com/@webcomponents/webcomponentsjs@2.1.3/webcomponents-loader.js"></script>`<br>

`<!-- 💁 OPTIONAL: Intersection Observer polyfill for better performance in Safari and IE11 -->`<br>
`<script src="https://unpkg.com/intersection-observer@0.5.1/intersection-observer.js"></script>`

`<!-- 💁 OPTIONAL: Resize Observer polyfill improves resize behavior in non-Chrome browsers -->`<br>
`<script src="https://unpkg.com/resize-observer-polyfill@1.5.1/dist/ResizeObserver.js"></script>`

`<!-- 💁 OPTIONAL: Fullscreen polyfill is required for experimental AR features in Canary -->`<br>
`<!--<script src="https://unpkg.com/fullscreen-polyfill@1.0.2/dist/fullscreen.polyfill.js"></script>-->`

`<!-- 💁 OPTIONAL: Include prismatic.js for Magic Leap support -->`<br>
`<!--<script src="https://unpkg.com/@magicleap/prismatic@0.18.2/prismatic.min.js"></script>-->`

<br>

* Then all you have to do is add the model viewer component below with your own 3D model in src, run your server and you have your 3D model on the web!<br>
some more attributes to add functionalties to you model viewer like rotating the camera or using other lighting can be found [[here|https://modelviewer.dev/]].

`<model-viewer src="https://cdn.glitch.com/36cb8393-65c6-408d-a538-055ada20431b/Astronaut.glb?1542147958948"`<br>
              `alt="A 3D model of an astronaut">`<br>
`</model-viewer>`

<br>
<br>

<h3>making a working "add hotspot" button</h3>
Next i want to add a working add hotspot button as seen [[here|https://modelviewer.dev/examples/tester.html]] and [[here|https://modelviewer.dev/editor/]] so site visitors can add annotations to the models.
although this is not an official feature of model viewer it can be done like in the tester example.
<br>
[[this|https://github.com/google/model-viewer/blob/93ee481548c64da745af04be2e55f2a04f73f8f5/packages/modelviewer.dev/src/tester.ts]] is the javascript with the function that the "add hotspot" button calls and [[here|https://github.com/google/model-viewer/issues/1233]] someone else tries to add this feature with some help from a model-viewer developer.