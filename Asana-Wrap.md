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
