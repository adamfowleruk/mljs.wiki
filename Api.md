> [Wiki](Home) ▸ **API Reference**

##API Documentation

Below are all the functions available in the public API. Private API and internal methods are not covered. See the raw JS files for code comments on these.

##Conventions used in this document
Any variable with _opt in the name is optional. You can either not provide a value or provide undefined. mldb will introspect other variables to correctly deduce the required function. E.g. if no docuri_opt provided by callback_opt should be - if docuri_opt is a function, mldb correctly sets callback_opt to this.

##Function categories

<b>Driver configuration</b>
 - <a href="#mldb.init">mldb Constructor</a> - Basic constructor. Sets initial default configuration
 - <a href="#mldb.configure">mldb.configure</a> - Override the default (vanilla install) db configuration
 - <a href="#mldb.setLogger">mldb.setLogger</a> - Override the default (console) Winston logger

<b>Database Management</b>
 - <a href="#mldb.exists">mldb.exists</a> (aka mldb.test) - Check if a database exists AND it has a valid REST API endpoint
 - <a href="#mldb.create">mldb.create</a> - Create a REST API instance, and it's content database
 - <a href="#mldb.destroy">mldb.destroy</a> - Destroy a REST API instance, and it's content database

<b>Document management</b>
 - <a href="#mldb.get">mldb.get</a> - Fetch a document by uri (aka id)
 - <a href="#mldb.save">mldb.save</a> - Save or Update a document
 - <a href="#mldb.saveAll">mldb.saveAll</a> - Save or Update a set of documents (FAST aware)
 - <a href="#mldb.merge">mldb.merge</a> - Merge an existing JSON document with the provided information
 - <a href="#mldb.delete">mldb.delete</a> (aka mldb.remove) - Delete a document

<b>Search</b>
 - <a href="#mldb.collect">mldb.collect</a> - Fetch documents in a collection
 - <a href="#mldb.list">mldb.list</a> - Fetch documents in a directory
 - <a href="#mldb.keyvalue">mldb.keyvalue</a> - Fetch document by value (key, element, attribute)
 - <a href="#mldb.search">mldb.search</a> - Plain text query using default grammar
 - <a href="#mldb.structuredSearch">mldb.structuredSearch</a> - Perform structured search

<b>ACID Transactions</b>
 - <a href="#mldb.begin">mldb.beginTransaction</a> (aka mldb.begin) - Start transaction
 - <a href="#mldb.commit">mldb.commitTransaction</a> (aka mldb.commit) - Commit transaction
 - <a href="#mldb.rollback">mldb.rollbackTransaction</a> (aka mldb.rollback) - Abandon transaction

<b>REST API Extensions</b>
 - <a href="#mldb.do">mldb.do</a> - Perform your own REST API call using mldb's helpers (E.g. new function, or your own extension)
 - <a href="#mldb.subscribe">mldb.subscribe</a> - subscribe to geospatial alert
 - <a href="#mldb.unsubscribe">mldb.unsubscribe</a> - unsubscribe to geospatial alert

<b>Utility functions</b>
 - <a href="#mldb.ingestcsv">mldb.ingestcsv</a> - Ingest a CSV file (FAST aware)
 - <a href="#mldb.fast">mldb.fast</a> - Wrap functions so they execute in parallel (see each function's docs)

##Alphabetical function list

<a name="mldb.begin">#</a> mldb.<b>begin</a>()

Begin a transaction. All altering functions subsequently called will be within this transaction boundary. Be aware that searches also execute within a transaction. Also, there is a transaction timeout on the server so it's not recommended to have longer running transactions across multiple requests.

Links: [REST API](https://docs.marklogic.com/REST/POST/v1/transactions)

- - - -
<a name="mldb.collect">#</a> mldb.<b>collect</b>()
- - - -
<a name="mldb.commit">#</a> mldb.<b>commit</b>()
- - - -
<a name="mldb.configure">#</a> mldb.<b>configure</b>()
- - - -
<a name="mldb.create">#</a> mldb.<b>create</b>(callback_opt)

Creates a database with the options within this mldb instance. To set the options, call configure before you call create.
- - - - 
<a name="mldb.init">#</a> mldb <b>Constructor</b>()

Lorem ipsum dolar sit amet
- - - -
<a name="mldb.delete">#</a> mldb.<b>delete</b>()
- - - -
<a name="mldb.destroy">#</a> mldb.<b>destroy</b>()
- - - -
<a name="mldb.do">#</a> mldb.<b>do</b>()
- - - -
<a name="mldb.exists">#</a> mldb.<b>exists</b>()
- - - -
<a name="mldb.fast">#</a> mldb.<b>fast</b>()
- - - -
<a name="mldb.get">#</a> mldb.<b>get</b>()
- - - -
<a name="mldb.ingestcsv">#</a> mldb.<b>ingestcsv</b>()
- - - -
<a name="mldb.keyvalue">#</a> mldb.<b>keyvalue</b>()
- - - -
<a name="mldb.list">#</a> mldb.<b>list</b>()
- - - -
<a name="mldb.merge">#</a> mldb.<b>merge</b>()
- - - -
<a name="mldb.rollback">#</a> mldb.<b>rollback</b>()
- - - -
<a name="mldb.save">#</a> mldb.<b>save</b>()
- - - -
<a name="mldb.saveAll">#</a> mldb.<b>saveAll</b>()
- - - -
<a name="mldb.search">#</a> mldb.<b>search</b>()
- - - -
<a name="mldb.setLogger">#</a> mldb.<b>setLogger</b>()
- - - -
<a name="mldb.structuredSearch">#</a> mldb.<b>structuredSearch</b>()
- - - -
<a name="mldb.subscribe">#</a> mldb.<b>subscribe</b>()
- - - -
<a name="mldb.ubsubscribe">#</a> mldb.<b>unsubscribe</b>()
- - - -
