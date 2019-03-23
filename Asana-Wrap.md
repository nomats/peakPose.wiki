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
## Private Methods
#### `_isPointBetween(point,boundary)` 
determines if `point` (single x or y co-ordinate) is between two points in array `boundary`.

example usage:
```
_isPointBetween(5,[3,7]) => true
_isPointBetween(5,[7,3]) => true
_isPointBetween(9,[3,7]) => false
```
