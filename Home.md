Welcome to the mldb wiki!

Not a huge amount to report yet. I'll update this WIKI with documentation eventually. For now, check out the code within the /test/basic folder in GitHub.

## Installation

`npm install mldb`

## Basic use to save a document, then fetch it again:-

```javascript
  var mldb = require("../../mldb");
  var db = new mldb(); // default options
  db.save({from: "test", to: "all", body: "wibble"},"/messages/1", {collection: "messages"},function(result) {
    // now fetch it
    var doc = db.get("/messages/1", function(result) {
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

## Additional information
 - [[API]] documentation
