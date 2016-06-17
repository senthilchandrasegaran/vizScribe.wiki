Adding new timeline visualizations are more involved than editing
existing timeline visualizations.
This is because it entails the following:
  1. Adding a new upload field in the `upload data` form.
  2. Editing the code at the server to add this new dataset.
  3. Adding a handler to send the code to the client
  4. Adding a function at the client-side code to visualize and interact
     with this data.

Before we get into details, let us take a look at the code organization:

<img src="https://github.com/senthilchandrasegaran/vizScribe/wiki/images/structure.png" alt="framework structure" width=450px/>

In adding a new timeline visualization, we will step through all necessary components of the code in the order mentioned above.

## 1. Adding a new upload field
A new dataset needs to be uploaded in order for it to be processed. Thus, the main application needs to handle the new dataset, and the HTML file that shows the upload fields (and the corresponding JavaScript code) need to be modified. Let's go through each of these in sequence.

### 1.1 Editing `app.js`

Open the file `app.js`.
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

### 1.2 Editing `index.html`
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


### 1.3 Editing `video_upload.js`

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
                console.log("newDataSeries file: " +
                            textFile.result.toString());

                $.ajax({
                    type: "POST",
                    url: "/newDataSeries_file",
                    data: { newDataSeriesFile:
                            JSON.stringify(textFile.result) }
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

And the corresponding html code:

## 2. Editing server-side code for the dataset


Description goes here

## 3. Adding handler to manage the code at the client

Description goes here

## 4. Adding a function to visualize and create interactions with the data

Description goes here


