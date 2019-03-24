# General

## Introduction
Asana Wrap is a package (well, not technically a package, *yet*) designed to wrap Pose Net objects and provide a simple interface for determining whether or not a pose conforms to various yoga poses.

## Example usage
```
import React from "react";
import * as posenet from '@tensorflow-models/posenet';
import Pose from "../../lib/posenetWrapper";

posenet.load().then(function(net){
  return net.estimateSinglePose(imageElement, imageScaleFactor, flipHorizontal, outputStride)
}).then(function(pose){
  var wrapped = new Pose(pose);
  console.log(wrapped.isMountainPose() ? "😊" : "😭");
})
```

In this example, the variable `wrapped` is defined using the `Pose` class from Asana Wrap. `Pose#isMountainPose()` is a method of a `Pose` object and determines the pose fits the Mountain Yoga pose.

## Methods
* `.isMountainPose()` Returns a `boolean`, `true` if pose conforms to Mountain Yoga pose.

# Contributor
## Adding New Pose Detection Methods
As of writing, new pose detection methods should be added to the `Pose` class in `./src/lib/posenetWrapper.js`. As this file grows it will be refactored into a more fit for large scale system.
## Private Methods
#### `bodypart(bodypart)`
Returns a bodypart object, based on the string `bodypart` 

Example usage:
```
var leftWrist = bodypart('leftWrist')
```
##### `bodypart().position`
Returns a hash with the x and y co-ordinate of the bodypart

Example Usage
```
var leftWrist = bodypart('leftWrist').position // => {x: somenumber, y: somenumber}
```

#### `_isStraight(points)`
Determines if `points` make a straight line or not.

**NOTE:**
* The `points` argument **must** be an array containing position objects of the form `{x: somenum, y:somenum}`
* Strictness of determination is specified by the `margin` property in the `MathModels` unit. This will be introduced as a default variable in `_isStraight` at some point in the immanent future but for now bare in mind that determination of straightness may be stricter or looser than you are expecting.

example usage: 
```
const c6 = this._isStraight([this.bodypart("leftAnkle").position,
                                this.bodypart("leftKnee").position,
                                this.bodypart("leftHip").position])
```

#### `_isHorizontal(points)`
Determines whether a series of points are parallel to the ground or not.
**Notes:**
* Analogous to _isStraight, but does NOT test for straightness.
* Requires `points` to be an **array** of position objects.
* Strictness is determined in `MathModels` default strictness parameter to be introduced soon.
```
_isHorizontal([{x: -1, y: 3},{x: 1,y: 3.1},{x: 3,y: 3.6},{x: 5,y: 3.3},
     {x: 7, y:2.9}, {x: 9, y:2.8}]) => true
```


#### `_angle(edgePoint1, middlePoint, edgePoint2)`
Returns the angle in degrees made by three points (position objects), **rounded to the nearest integer**.

example usage:
```
_angle({x: 12, y: 5},{x: 0, y: 0},{x: 12, y: 0}) => 23
```

#### `_isPointBetween(point,boundary)` 
Determines if `point` (single x or y co-ordinate) is between two points in array `boundary`.

example usage:
```
_isPointBetween(5,[3,7]) => true
_isPointBetween(5,[7,3]) => true
_isPointBetween(9,[3,7]) => false
```
## Testing
### Testing
Examples of how to test new pose recognition functions can be seen in `./src/lib/posenetWrapper.test.js`. As of now this is very dis-organised and will be refactored over the next week, but writing tests in here for this weekend should be OK.
### Gathering sample data
An example of how to write/read sample data can be seen in `./spec/posenet_sample/neutral_pose_testing.js`. **Don't edit this file**, instead please create your own file for the pose you are gathering sample data for.

As of writing, the process of gathering Posenet sample data to test is very manual and labor intensive. Run an html script like the following in your browser:

```
<script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs"></script>
<script src="https://cdn.jsdelivr.net/npm/@tensorflow-models/posenet"></script>


<script type="text/javascript">

var imageScaleFactor = 0.5;
var outputStride = 16;
var flipHorizontal = false;


function runBoy(imageElement) {
  posenet.load().then(function(net){
    return net.estimateSinglePose(imageElement, imageScaleFactor, flipHorizontal, outputStride)
  }).then(function(pose){
    console.log(pose);
  })
}
</script>

<img src="YOUR URL HERE" id="sample" crossorigin="anonymous" width="600px">
<script type="text/javascript">
  var firstGuy = document.getElementById('sample')
  runBoy(firstGuy)
</script>
```

Replace `YOUR URL HERE` with a suitable image url which links to the test data you want to turn into Posenet sample data. You can then grab the object from the browser console. **BE CAREFUL**, while you can copy and paste most of the details, you will have to make sure you don't copy any of the chrome contractions such as `{...}` by mistake. Like I said, it's annoyingly labour intensive but as of writing we haven't focused on making it easier.