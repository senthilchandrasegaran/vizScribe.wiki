**IMPORTANT:**
Before delving into this page, we recommend that you spend some time going through the sections on [installing and running VizScribe](https://github.com/senthilchandrasegaran/vizScribe/wiki) and [customizing timeline visualizations](https://github.com/senthilchandrasegaran/vizScribe/wiki/Customizing-Timeline-Visualizations).

Adding new timeline visualizations are more involved than editing
existing timeline visualizations.
This is because it entails the following:
  1. Editing the server-side code to handle the new dataset
  2. Editing the client-side code (HTML & JavaScript) to upload the data, and
  3. Editing the client-side code (HTML & JavaScript) for the interface to display the data

Before we get into details, let us take a look at the code organization:

<img src="https://github.com/senthilchandrasegaran/vizScribe/wiki/images/code_structure.png" alt="framework structure" width=650px/>

In adding a new timeline visualization, we will step through all necessary components of the code in the order mentioned above.

## 1. Editing the server-side code to handle the new dataset
A new dataset needs to be uploaded in order for it to be processed. Thus, the main application needs to handle the new dataset.
To do this, open the file `app.js`.
The file contains three sections that are relevant to the new dataset.
The first is the section marked by the comment `UPLOAD DATA TO THE SERVER`.
Look for the code commented `TO ADD NEW DATASET`.
This contains a set of key,value pairs of datasets and their variable
names that need to be sent to the server from the client (at
`index.html`) and then from the server, sent to the client (at
`main.html`).
The code to be modified (currently commented in the file) is as follows. Remember to make a copy of the code and then uncomment the copy.

```javascript
app.get('/', function (req, res) {
    res.render('index.html', {
        ...
        ...
        newDataSeries: newDataSeries,
        newDataSeriesOutput: newDataSeriesOutput
    });
});
```
The variable `newDataSeries` is a placeholder for the new data of interest, you can change it to a more meaningful variable name.

You need to then create `get` and `post` functions to send the data to the server and back.
To do this, scroll to the section commented `HANDLE UPLOADED DATA:HOST URL`, and find the comment block `TO ADD NEW DATASET`.
Create a copy of this commented code, and uncomment it.

```javascript
app.post('/newDataSeries_file', function (req, res) {
    var newDataSeriesFileParams = req.body;
    newDataSeriesOutput.target = newDataSeriesFileParams.newDataSeriesFile;
    res.end();
});

app.get('/receive_newDataSeries_file', function (req, res) {
    res.writeHead(200);
    res.write(newDataSeriesOutput.target);
    res.end()
});
```
Remeber to be consistent with the naming of the variables `newDataSeries` and `newDataSeriesOutput`.

Finally, find the code commented `DATA ON CLIENT PAGE`, go the code block commented `TO ADD NEW DATASET`, and uncomment:

```javascript
app.get('/main', function (req, res) {
    res.render('main.html', {
        ...
        ...
        newDataSeries: newDataSeries,
        newDataSeriesOutput: newDataSeriesOutput,
    });
});
```
Again, maintain consistency with the names of the variables.

## 2. Editing the client-side code (HTML & JavaScript) to upload the data

The home page for the application (`index.html`) contains all the upload fields, and it uses code placed in the file (`video_upload.js`) to handle the uploads.
You will thus need to edit both files to incorporate the new dataset.

### 2.1 Editing `index.html`
A new upload field needs to be created on the application 'home' page, `index.html`.
To do this, open `index.html`, and scroll down to the `<table>` tag, which houses all the upload fields.
Create an additional table row (the `<tr>` element), according to the format below:

```html
<table>
  ...
  ...
  <tr>
    <td>
      <label for=<%= newDataSeries.id %> >Select new data series file: </label>
      <input id=<%= newDataSeries.id %> type="file" />
      <output id=<%= newDataSeriesOutput.id %> />
    </td>
    <td>CSV File</td>
    <td><div id='newDataSeriesProgress'></div></td>
  </tr>
</table>
```

Remember to keep the variable name for `newDataSeries` and `newDataSeriesOutput` consistent with the rest of the code above.


### 2.2 Editing `video_upload.js`

The JavaScript file that is referenced in `index.html` is `video_upload.js`.
In the file, find the code block commented `TO ADD NEW DATA SERIES`, make a copy of the commented code and uncomment it. It should look like this (note there are two sections in the below snippet, separated by `...`, both snippets available as commented blocks of code in the file.

```javascript
if (window.File && window.FileList && window.FileReader) {
    ...
    ...
    var filesInputN = document.getElementById(newDataSeries.id);
    ...
    ...
    filesInputN.addEventListener("change", function (event) {
        var files = event.target.files; //FileList object
        var output = document.getElementById(newDataSeries.id);

        for (var i = 0; i < files.length; i++) {
            var file = files[i];
            var dataReader = new FileReader();
            dataReader.addEventListener("load", function (event) {
                var textFile = event.target;

                $.ajax({
                    type: "POST",
                    url: "/newDataSeries_file",
                    data: { newDataSeriesFile: JSON.stringify(textFile.result) }
                }).done(function (msg) {
                    console.log("newDataSeriesfile Saved: " + msg);
                });

            });

            dataReader.readAsText(file);
            console.log("newDataSeriesfile read!");
        }

    });
} else {
    console.log("Your browser does not support File API");
}
```

Remember to change the `'N'` in `filesListN` to an appropriate number
that has not already been used in the code.

## 3. Editing the client-side code for the interface to display the data

As with the above edits, you will need to make edits to the HTML file that displays the interface to the user (`main.html`), and the corresponding JavaScript code.
The JavaScript code in this case is split into two files.
The code in `main.js` handles the data as it comes from the server, and the display of the corresponding HTML element that houses the visualization for this particular dataset.
The code that determines how the data is presented to the user is housed in a separate file called `newDataViz.js`, which is a template.
You will need to create a copy of the file and give it a more meaningful name.
We will go through the edits to these three files systematically.

### 3.1 Editing `main.html`

Text goes here
All timeline visualizations are housed in a div called `'bottomleft'`.
Look for the code with the comment `TO ADD NEW DATASET`, and you will find the code below commented out.
Make a copy of this code, uncomment it, and rename the Div IDs to be consistent with the variable names so far.

```html
<div id="newDataSeriesTitle" class="header, timeSequenceVizTitle">
  New Data Time Sequence Chart [click to contract view]
</div>
<div id="newDataSeries" class="timeSequenceViz">
  <div id="newDataSeriesContent" class="timeSequenceVizContent"/>
  <svg id="newDataSeriesScrubber" class="timeSequenceVizScrubber"/>
</div>
```

### 3.2 Editing `main.js`

We saw how `main.html` contains a nested set of `div` elements in which
the new dataset will be displayed in an appropriate visualization.
The div element itself (regardless of the data displayed), is programmed to behave in certain ways.
Let's edit the code to establish this behavior and make it consistent with the remaining time-sequence-visualizing `div` elements.

As with the code you have edited so far, all relevant lines/blocks of code are marked with the commented text `TO ADD NEW DATASET`.
Follow these breadcrumbs through the `main.js` file as well, and you should be okay.
First, the height of the div element.
This can be toggled so that the div can be "minimized" or "maximized" by the user, so let's initiate it at zero.

```javascript
var newDataSeriesHeight = 0;
```
As before, make a copy of the above line (commented in `main.js`) and
change the variable name to something meaningful and consistent with the
code so far.

Once the window loads, you can look for the div and obtain its height, storing it in the above established variable. Look for the function checking for the window loading.
This height is passed to a function called `toggleMinMax` which toggles
the maximization and/or minimization of the Div Element.

Note that the functions below such as `window.onload` and `player.on('loadedmetadata'..)` are already in place and are mentioned here only to make it clear where the new additions are.
Only the code snippets marked by the `TO ADD NEW DATASET` comments are
the additions.

```javascript
window.onload = function(){
    ...
    ...
    /* TO ADD NEW DATASET...*/
    newDataSeriesHeight = $("#newDataSeries").height();
    ...
    ...
    player.on('loadedmetadata', function () {
        ...
        var fileTemp = $.ajax({
            ...
            ...
        }).done(function (data) {
            ...
            ...
            /* TO ADD NEW DATASET...*/
            toggleMinMax("newDataSeriesTitle", "newDataSeries",
                         "newDataseries Chart", newDataSeriesHeight);
        });
        ...
        ...
    });
};
```

In order to add the "video scrubber", i.e. the vertical red line that is
overlaid on top of the time sequence visualizations and shows the video
progress, we add the following code.
Note that the code snippet is also called upon window.onload, so as with
the above code, we write enclosing functions to provide context.

```javascript
window.onload = function(){
    ...
    ...
    player.on('loadedmetadata', function () {
        ...
        var fileTemp = $.ajax({
            ...
            ...
        }).done(function (data) {
            ...
            ...
            vidPlayer.ready(function () {
                ...
                ...
                /* TO ADD NEW DATASET...*/
                var $newDataSeriesScrubberProgress = $("#newDataSeriesScrubber");
                newDataSeriesOffsetMargin =
                    $("#newDataSeries").height() +
                    parseFloat($("#newDataSeries")
                        .css("border-top-width").split("px")[0]) +
                    parseFloat($("#newDataSeries")
                        .css("border-bottom-width").split("px")[0]);
                $newDataSeriesScrubberProgress.css({"margin-top": 0-actOffsetMargin});

                vidPlayer.on('timeupdate', function (e) {
                    ...
                    ...
                    /* TO ADD NEW DATASET...*/
                    $newDataSeriesScrubberProgress.width((percent * 100.0)+"%");
                });
            });
            ...
            ...
        });
        ...
        ...
    });
};
```
Finally, for the actual handling of the new dataset, we need to receive the data from the server, and generate a visual representation for it. The bit of code below will receive the dataset from the server, and pass it to a function `newDataViz`, saved in a file of the same name.
As always, _this code is already in the main.js file._ Search for the text "TO ADD NEW DATASET", and uncomment the code below.
Again, change the name of the variables to be consistent with the changes described earlier in this Wiki.

```
window.onload = function(){
    ...
    ...
    player.on('loadedmetadata', function () {
        ...
        ...
        /* TO ADD NEW DATASET... */
        var newDataSeriesFile;
        var fileTempN = $.ajax({
            type: "GET",
            url: "/receive_newDataSeries_file",
            dataType: "text"
        }).done(function (newData) {
          if (typeof newData === "string" && newData !== ""){
            newData = JSON.parse(newData);
            console.log("new Data Series file received!");
            // generate beautiful visuals
            newDataSeriesViz(newData, player, transGraphData);
            // check file newDataViz.js for how this function works
          } else {
            // hide everything, data hasn't been uploaded.
            $('#newDataSeriesTitle').hide();
            $('#newDataSeries').hide();
            console.log("new Data Series divs are now hidden");
          }
        }); // end of stuff to do with newDataSeries
    });
};
```

### 3.3 Editing (a copy of) `newDataViz.js`

Finally, we reach the function where we determine _how to show_ the new
dataset.
To do this, first navigate to the folder
`public/javascripts/timelineViz` and make a copy of the file
`newDataViz.js`.
Rename the copy to a meaningful name (indicative of your dataset) and
open it.

The file contains one function, `newDataViz`, which is called in
`main.js` (see above).
The function takes three arguments: `newData`, the data itself, which
i in the form of a string, `player` which is the video player object,
and `transGraphData`, which is the transcript visualization data.
We need these last two arguments to link the new visualization to the
video timeline and the transcript timeline.

We first convert the data from a string to an array (`newDataArray`).
Each row in this array has to have _at least_ the following information:
a timestamp, a speaker identifier (consistent with the remaining
time-sequence data), and a data value corresponding to the timestamp and
speaker.

```javascript
function newDataViz(newData, player, transGraphData){
  var newDataArray = newData.split("\n");
  var numSpeakers = newDataArray[0].split(",").length - 1;
  var speakerList = newDataArray[0]
                      .split(",")
                      .slice(1, newDataArray[0].length-1);
```

Once the data is formatted into a proper array and the speakers are
identified, we need to generate visuals.
We first establish the dimensions of the visualization. This
visualization is in the form of a scalable vector graphics, or SVG file,
identified here by the variable `newDataSVG`.
D3 has excellent functions to handle such data mapping using its
built-in _domain_ and _range_ functionality.
We map the time duration to the width of the visualization, and the
number of speakers/subjects to the height.

```javascript
  // generate visuals
  d3.select("#newDataSeriesContent").selectAll("svg").remove();
  var newDataW = $("#newDataSeriesContent").width()-2;
  var newDataH = $("#newDataSeries").height()-2;

  var newDataSVG = d3.select("#newDataSeriesContent").append("svg")
                     .attr("width", newDataW)
                     .attr("height", newDataH)
                     .style({"border" : "1px solid #d0d0d0"});
  var newDataScaleX = d3.scale.linear()
                        .domain([0, videoLenSec])
                        .range([0, newDataW]);
  var newDataScaleY = d3.scale.linear()
                        .domain([0, numSpeakers])
                        .range([0, newDataH]);
  var newDatascalesp = d3.scale.linear()
                         .domain([0,1])
                         .range([0, newDataH/numSpeakers]);
```
We then create an array of data objects from the data Array, mapping
various data attributes to their visual attributes.
In this case, the data attributes are being mapped to the locations,
dimensions, and color of D3's `rect` element, so the data array will
have appropriate attributes.

```javascript
  var newPlotData = [];

  for (speakerIndex=0; speakerIndex<numSpeakers; speakerIndex++){
    var prevTime = 0;
    for (var i=1; i<newDataArray.length; i++){
      var spRow = newDataArray[i].split(",");
      if (spRow.length > 1){
        var d = {};
        var timeStampSec = hmsToSec(spRow[0]);
        d.x = newDataScaleX(timeStampSec);
        d.width = 2;
        d.height = newDataScaleY(spRow[speakerIndex+1]);
        d.y = newDataScaleY(numSpeakers-speakerIndex) - d.height;
        d.y0 = newDataScaleY(numSpeakers-speakerIndex-1);
        d.timeStamp = timeStampSec;
        d.speaker = speakerList[speakerIndex];
        d.dataValue = parseFloat(spRow[speakerIndex+1]);
        d.fillColor = speakerColors[speakerIndex];
        newPlotData.push(d);
        prevTime = timeStampSec;
      }
    }
  }
```

We then need to establish how this visualization will interact with the
dataset.
A useful interaction is to display a tooltip on mouseover.
We first define this tooltip:

```javascript
  var newDataTip = d3.tip()
                    .attr('class', 'd3-tip')
                    .direction('s');
  newDataSVG.call(newDataTip);
```

We then go through the data object array and create D3 `rect` objects
for each element in the array.

```javascript
  var newDataRects = newDataSVG.selectAll("rect")
        .data(newPlotData)
        .enter()
        .append("rect")
        .attr("x", function(d){return d.x;})
        .attr("y", function(d){return d.y;})
        .attr("width", function(d){return d.width;})
        .attr("height", function(d){return d.height;})
        .attr("fill", function(d){return d.fillColor;})
        .attr("z-index", "10")
```

This isn't over yet! Note the absence of the semicolon at the end of the line.
While creating each `rect` object, let's add interaction behaviors as well.
In this case, we highlight the element on which the mouse hovers, and show the tooltip.
On mouseout, the original appearance is restored to the `rect` element and the tooltip is hidden.

```javascript
        /* Show tooltip on mouseover */
        .on('mouseover', function(d){
          d3.select(this).attr('height', newDataScaleY(1));
          d3.select(this).attr('width', 2);
          d3.select(this).attr('y', d.y0);
          d3.select(this).attr('fill', greenHighlight);
          d3.select(this).attr('fill-opacity', 1);
          newDataTip.html(d.speaker + ": " + d.dataValue).show();
        })
        /* hide tooltip on mouseout */
        .on('mouseout', function(d){
          d3.select(this).attr('height', d.height);
          d3.select(this).attr('width', d.width);
          d3.select(this).attr('y', d.y);
          d3.select(this)
            .attr("fill", function(d){
              return d.fillColor;
            })
            .attr("fill-opacity", function(d){
              return d.fillOpacity;
            })
          newDataTip.hide();
        })
```

Again, the statement is not over! We still need to define what happens
if the user "clicks" on a `rect` element.
In this case, we skip the video to the corresponding timestamp, and
scroll the transcript to the dialog uttered closest to the timestamp.

```javascript
        /* On mouse click, skip video to corresponding time and
         * scroll transcript to corresponding speech event */
        .on('click', function(d){
          player.currentTime(d.timeStamp);
          for (var i=0; i<transGraphData.length-1; i++){
            var tObj = transGraphData[i];
            var tObjNext = transGraphData[i+1];
            if (d.timeStamp >= tObj.timeStamp &&
                d.timeStamp <= tObjNext.timeStamp){
              transGraphIndex = i+1;
              var scrollIndex = 0;
              if (i > 10 ||
                  i < transGraphData.length-10){
                scrollIndex = i-10;
              } else {
                scrollIndex = 0;
              }
              var transScrollItem = $('#transTable tr')
                                        .eq(scrollIndex)
                                        .children().last();
              var transClickItem = $('#transTable tr')
                                        .eq(transGraphIndex)
                                        .children().last();
              transClickItem.addClass('hoverHighlight')
                            .delay(2000)
                            .removeClass('hoverHighlight',
                                         {duration:500});
              // this small snippet below to scroll the transcript to
              // show the line corresponding to the item selected in
              // transgraph
              $('#transContent').scrollTo($(transScrollItem),
                                          {duration: 'slow',
                                           transition: 'ease-in-out'});
            }
          }
        });
} /* END OF FUNCTION */
```

That's it! Remember to have variable names that are consistent with the
rest of the code.
You are ready to test the new dataset visualization. Don't be afraid to
experiment with different D3 representations.
This may also be a good time for you to revisit the Wiki page on [customizing timeline visualizations](https://github.com/senthilchandrasegaran/vizScribe/wiki/Customizing-Timeline-Visualizations).

**IMPORTANT!**

Make sure you add this file as a source in `main.html`.
