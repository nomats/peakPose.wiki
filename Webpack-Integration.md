Webpack is used to bundle Asana Wrap with Pose Net modules and deliver them in one encapsulated script.

# `webpack` on Asana App
## Bundling dependencies
Install dependencies with 
```
> $ yarn
```
Run webpack from the root directory with 
```
> $ npx webpack
```
## Entry Point + Output
Default entry point:
```
./src/lib/bundleEntry.js
```
Default output file:
```
./dist/megaScript.js
```
These can be configured in `./webpack.config.js`

## Adding dependencies
any files included using `import` in `bundleEntry.js` will be included in the output. 
Additional functionality using the dependencies (i.e. wrapping a pose net pose or setting internal html) may be written directly into `bundleEntry.js`

## Background
### What is `webpack`?
`webpack` is an `npm` module which can concatenate a (or several) javascript files with it's requirements into one self sufficient `js` script suitable for web.
### What does it do for `Asana`?
As of writing, Asana is designed to be a react based single web page application, which does all it's heavy lifting and logic processing in the browser. In order to do that, we need to bring in a bunch of external and internal dependancies (Pose Net, Asana Wrap). `webpack` gathers them all together and hands them over to us in one combined script.

## Development log
### [Research](https://github.com/nomats/asanaApp/tree/webpack-spike)
The [getting started documentation](https://webpack.js.org/guides/getting-started/) was a useful training exercise for getting to grips with webpack.
**NOTE:** `module.exports` may not be mixed with `import`. This was solved from [this stack overflow post](https://stackoverflow.com/questions/47720354/how-can-i-fix-webpack-related-error-cannot-assign-to-read-only-property-export?rq=1)
### [Environment set-up](https://github.com/nomats/asanaApp/commit/090993dee91a23b9998acd90a3327ae690418242)
By the documentation dependencies caused trouble for us since `create react app` already comes with a `webpack` dependency. The only additional dependancy included is for the `webpack` CLI.
### [Configuring `webpack`](https://github.com/nomats/asanaApp/commit/fc0fc9d461e3d18b1d73e1516ff0c8dc38b72b2b)
Here we set up the entry and exit points for `webpack` to reference when we run `npx webpack`