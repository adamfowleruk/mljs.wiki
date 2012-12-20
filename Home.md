Welcome to the mldb wiki!

 - Please read [the API documentation](https://github.com/adamfowleruk/mldb/wiki/Api) for all samples and functions available
 - Also, as this is a new project, please consult [the latest status readme](https://github.com/adamfowleruk/mldb/blob/master/progress.md) on what has been tested

## Installation

`npm install mldb`

## Basic use to save a document, then fetch it again:-

```javascript
  var mldb = require("../../mldb");
  var db = new mldb(); // default options
  db.save({from: "test", to: "all", body: "wibble"},"/messages/1", {collection: "messages"},function(result) {
    // now fetch it
    db.get("/messages/1", function(result) {
      // now print it
      logger.debug("****** Doc content: " + JSON.stringify(result.doc));
      // now delete it
      db.delete("/messages/1", function(result) {
        logger.debug("****** Doc deleted");
      });
    });
  });
};
```

Anything else required, please add an issue to the tracker.
