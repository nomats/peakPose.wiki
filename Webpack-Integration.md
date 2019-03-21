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
## Background
### What is `webpack`?
`webpack` is an `npm` module which can concatenate a (or several) javascript files with it's requirements into one self sufficient `js` script suitable for web.
### What does it do for `Asana`?
As of writing, Asana is designed to be a react based single web page application, which does all it's heavy lifting and logic processing in the browser. In order to do that, we need to bring in a bunch of external and internal dependancies (Pose Net, Asana Wrap). `webpack` gathers them all together and hands them over to us in one combined script.