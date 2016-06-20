Now that you're familiar with the [base features of
VizScribe](https://github.com/senthilchandrasegaran/vizScribe/wiki), let's go
back to the 'uploading data' page:

![upload page](https://github.com/senthilchandrasegaran/vizScribe/wiki/images/upload_activitylog.png)

Now we have already seen how to prepare and upload the video and time-stamped transcripts.
Let us say that in addition to this data, we have equipped all subjects
with activity sensors. These could very well be commercially-available
fitness trackers (such as Fitbit or Jawbone), accelerometer data
from the subjects' smartphones, or as in this case, using wearable
[sociometric badges](http://hd.media.mit.edu/badges/).

![sociometric badge](https://github.com/senthilchandrasegaran/vizScribe/wiki/images/socsensor.jpg)

The badge, developed by [Sandy Pentland's
group](http://hd.media.mit.edu/) at the MIT Media Lab, can be used to
measure interaction data such as the amount of face-to-face
interactions, conversational time and overlaps, and physical proximity,
but also physical activity levels, which is what we are interested in
for this dataset.

We format the physical activity data this way:

```
time,subject1,subject2,subject3,subject4
00:00:00,0.0069866,0.01162845,0.00321436,0.00214975
00:00:01,0.00758315,0.00368185,0.0031262,0.00111225
```
The timestamps are in `hh:mm:ss` format, and each row contains activity
measures for all subjects (in this case, there are four).

Let us first upload this data and see how it integrates with the rest of
the views, before we delve into the code.

# Activity Timeline
In the current implementation of the activity timeline, the values are
mapped to color intensity.
Thus, darker regions of the activity timeline correspond to higher
activity levels.
Clicking on a timeline item skips the video to that particular time, so
you can see the activity it corresponds to.
At the same time, the transcript also scrolls to the corresponding
timestamp.

![activity timeline](https://github.com/senthilchandrasegaran/vizScribe/wiki/images/activity_timeline.png)


In the image above, we can see that the activity corresponds to one of the subjects getting up from his chair.

# Customizing the Timeline View

In order to access the code that handles this timeline view, navigate to the following folder:

```
$ cd public/javascripts/timelineViz/
```

In this folder, open the file `activityViz.js`, which contains the code for the visualization seen above.
You can see that the timeline is formed of D3 `rect` SVG elements.
The html file contains a div element called `activityLogContent` to which we use `d3` to append an SVG element.

```javascript
var activitySVG = d3.select("#activityLogContent").append("svg")
                    .attr("width", activityW)
                    .attr("height", activityH)
                    .style({"border" : "1px solid #d0d0d0"});
```

Each element in the activity dataset is mapped to an attribute of a corresponding data object `d`.

```javascript
d.x = activityScaleX(timeStampSec);
d.width = 2;
d.height = activityScaleY(1);
d.y = activityScaleY(numSpeakers-speakerIndex) - d.height;
d.y0 = activityScaleY(numSpeakers-speakerIndex-1);
d.timeStamp = timeStampSec;
d.speaker = speakerList[speakerIndex];
d.actValue = parseFloat(spRow[speakerIndex+1]);
d.fillColor = speakerColors[speakerIndex];
d.fillOpacity = actScale(spRow[speakerIndex+1]);
```
Note that `d.fillOpacity` is mapped to the actual activity value from the original dataset.
The attributes of these data elements are then mapped to attributes of a `d3 rect` element:

```javascript
var activityRects = activitySVG.selectAll("rect")
      .data(activityPlotData)
      .enter()
      .append("rect")
      .attr("x", function(d){return d.x;})
      .attr("y", function(d){return d.y;})
      .attr("width", function(d){return d.width;})
      .attr("height", function(d){return d.height;})
      .attr("height", function(d){return d.height;})
      .attr("fill", function(d){return d.fillColor;})
      .attr("fill-opacity", function(d){return d.fillOpacity;})
```

We can see above how the `d.fillOpacity` attribute is directly mapped to the opacity of the `rect` element, which is what gives us the timeline below:

![activity rects](https://github.com/senthilchandrasegaran/vizScribe/wiki/images/activityrects.png)

If you are familiar with D3, you can change the mapping above, to, say, map the activity levels to heights of the `rect` elements, or map it to a `path` element:

```javascript
  d.height = actScale(spRow[speakerIndex+1]);
```

In which case you would get an activity timeline that looks more like this:
![activity area](https://github.com/senthilchandrasegaran/vizScribe/wiki/images/continuous_timeseries.png)


Interactions are added through the `.on('mouseover')` or `.on('click')` events:

```javascript
.on('mouseover', function(d){
  d3.select(this).attr('height', activityScaleY(1));
  d3.select(this).attr('width', 2);
  d3.select(this).attr('y', d.y0);
  d3.select(this).attr('fill', greenHighlight);
  d3.select(this).attr('fill-opacity', 1);
  activityTip.html(d.speaker + ": " + d.actValue).show();
})
```
You can experiment with different timelines to choose one that most appropriately represents your dataset.

Next, we shall delve deeper into the code to see how we might add more timelines to the visualization.

[Next: Adding new timeline visualizations>>](https://github.com/senthilchandrasegaran/vizScribe/wiki/Adding-New-Timeline-Visualizations)

