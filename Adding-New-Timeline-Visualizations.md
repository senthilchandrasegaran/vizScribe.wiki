Adding new timeline visualizations are more involved than editing
existing timeline visualizations.
This is because it entails the following:
  1. Editing the server-side code to handle the new dataset
  2. Editing the client-side code (HTML & JavaScript) to upload the data, and
  3. Editing the client-side code (HTML & JavaScript) for the interface to display the data

Before we get into details, let us take a look at the code organization:

<img src="https://github.com/senthilchandrasegaran/vizScribe/wiki/images/structure.png" alt="framework structure" width=450px/>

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
                    parseFloat($("#newDataSeries").css("border-top-width").split("px")[0]) +
                    parseFloat($("#newDataSeries").css("border-bottom-width").split("px")[0]);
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

Description goes here


