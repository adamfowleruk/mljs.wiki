Welcome to the mldb wiki!

 - Wondering why bother? Read the [[Why Do I Care?]] page
 - If you're wondering how MLJS compares to the Visualisation Widgets, read [MLJS Versus...](https://github.com/adamfowleruk/mldb/wiki/MLJS-Versus)
 - Please read [the API documentation](https://github.com/adamfowleruk/mldb/wiki/Api) for all samples and functions available
 - Also, as this is a new project, please consult [the latest status readme](https://github.com/adamfowleruk/mldb/blob/master/progress.md) on what has been tested
 - To avoid event driven programming { braces hell } please [read the style sample](https://github.com/adamfowleruk/mldb/blob/master/samples/001-code-style.js) for hints and tips
 - You can also read the [Design document](https://github.com/adamfowleruk/mldb/wiki/Design)
 - Or see the [[Applications developed with mljs]]

## Where to start?

Best to [Install the MLJS Samples web application](http://adamfowleruk.github.io/mljs/apidocs/core/tutorial-013-browser-samples-app.html) in MarkLogic and browse what is available. Then head over to the [tutorials](http://adamfowleruk.github.io/mljs/apidocs/core/tutorial-all.html) list and start from there.

## MarkLogic World Apr 2013 (V 0.6) release update!

To celebrate my lightning talk session at MarkLogic World on Tue 8th April 2013 I've updated MLDB to include support for in browser, in addition to the default in Node.JS, execution! You can read more about this in:
 - [Deploying MLJS](https://github.com/adamfowleruk/mldb/wiki/Deploying-MLJS)
 - [Browser Widgets](https://github.com/adamfowleruk/mldb/wiki/Browser-Widgets)

## Installation

`npm install mldb`

## Basic use to save a document, then fetch it again:-

```javascript
  var mldb = require("mldb");
  var db = new mldb(); // default options
  db.save({from: "test", to: "all", body: "wibble"},"/messages/1", {collection: "messages"},function(result) {
    // now fetch it
    db.get("/messages/1", function(result) {
      // now print it
      console.log("Doc content: " + JSON.stringify(result.doc));
      // now delete it
      db.delete("/messages/1", function(result) {
        console.log("Doc deleted");
      });
    });
  });
};
```

Anything else required, please add an issue to the tracker.