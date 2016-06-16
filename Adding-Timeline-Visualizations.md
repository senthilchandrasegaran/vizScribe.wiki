Now that you're familiar with the base features of VizScribe, let's go
back to the 'uploading data' page:

![upload page](https://github.com/senthilchandrasegaran/vizScribe/wiki/images/upload_activitylog.png)

Now we have already seen how to prepare and upload the video and time-stamped transcripts.
Let us say that in addition to this data, we have equipped all subjects
with activity sensors. These could very well be commercially-available
fitness trackers (such as Fitbit, Jawbone, etc.), accelerometer data
from the subjects' smartphones, or as in this case, using wearable
[sociometric badges](http://hd.media.mit.edu/badges/).

![sociometric badge](https://github.com/senthilchandrasegaran/vizScribe/wiki/images/socsensor.jpg)

The badge, developed by [Sandy Pentland's group](http://hd.media.mit.edu/) at the MIT Media Lab, can be used to measure interaction data such as the amount of face-to-face interactions, conversational time and overlaps, and physical proximity, but also physical activity levels, which is what we are interested in for this dataset.

We format the physical activity data this way:

```
time,subject1,subject2,subject3,subject4
00:00:00,0.0069866,0.01162845,0.00321436,0.00214975
00:00:01,0.00758315,0.00368185,0.0031262,0.00111225
```
The timestamps are in `hh:mm:ss` format, and each row contains activity measures for all subjects (in this case, there are four).

Let us first upload this data and see how it integrates with the rest of the views, before we delve into the code.
