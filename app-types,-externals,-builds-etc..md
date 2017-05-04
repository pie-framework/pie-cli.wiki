In the src, we have the notion of an app type. These define what gets built/served. We use these to build and/or serve a pie item, but with a different ui, or with modifications to the bundle. They also allow you to add build/prepare additional files beyond js.

The app types are: 

* default - builds `pie-view.js`, `pie-controllers.js` and `pie-item.js` (if you add `--includeComplete`). `pie-view.js` contains the client-side logic, `pie-controllers.js` the controllers logic. `pie-item` defines a custom element `<pie-item>` that bootstraps the ui and uses a client side controller.
* info - serves a ui that contains the readme, pkg info, and a demo that will render the player and configure ui for the item side by side.
* item - serves a ui that contains only the player rendering of the item.
* catalog - builds and creates a `.tgz`, that contains a js bundle and assets for use with the `pie-catalog` web app. Externalizes react and lodash. It also adds additional files to the bundle like the readme, and package.json.

There is a proposal to expose some of this control to the end user. This could range from allowing full control (via an app type module to be plugged in), to limited options (like just adding flags to allow certain libs to be externalized).

Allowing full control via a pluggable module, allows the end user to do many things, to prepare something for the context within which they'd like to run. For example, for the example site the module could create a mega bundle of multiple items that could run on a single page.

> Note: We still don't have any version checking for a regular build. So if there are 2 pie elements that depend on the same framework but with breaking versions, we use npm to bundle that. But some frameworks make use of the global namespace, at which point we may have issues. It may be that the version checking below should be included more generally with the ability to add external version ranges.


# Externals

Allowing externals means that version control of the externalized lib will no longer be controlled as part of the build process. Instead version mismatch errors would occur at runtime.

* It is possible that an element may depend on version `1.0.0` of framework `X`, but the context within which it runs uses `2.0.0`.

* There should be safeguards in place to catch such a version mismatch.  
  * compile time safeguard ->
  * run time safeguard -> 
* As part of the manifest, the external lib version should be reported (refined to a range and resolved version). To allow a developer wishing to run the bundle in the targeted context do their own checks that the item is likely to run successfully.

## Examples

```
pie pack --external react@^16.0.0 # externalise react and the context within which the bundle will run will satisfy the `^16.0.0` range.
```
during build: 
* check the item dependency tree - make sure that the resolved `react` version for the item satisfies the externals version range. If it fails report an error. "You are trying to externalize react to run in a context that has ^16.0.0, but the item uses react@^15.4.0."

creates: 
* pie-view.js - with `react` externalized
* pie-controllers.js - the controllers module
* manifest.json - with info about the external and internal framework dependency.