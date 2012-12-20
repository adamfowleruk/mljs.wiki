> [Wiki](Home) ▸ **API Reference**

##API Documentation

Below are all the functions available in the public API. Private API and internal methods are not covered. See the raw JS files for code comments on these.

##Conventions used in this document
Any variable with _opt in the name is optional. You can either not provide a value or provide undefined. mldb will introspect other variables to correctly deduce the required function. E.g. if no docuri_opt provided by callback_opt should be - if docuri_opt is a function, mldb correctly sets callback_opt to this.

<b>Database configuration</b>
 - <a href="#mldb.init">mldb Constructor</a>
 - <a href="#mldb.configure">mldb.configure</a>
 - <a href="#mldb.setLogger">mldb.setLogger</a>

<b>Database Management</b>
 - <a href="#mldb.exists">mldb.exists</a>
 - <a href="#mldb.create">mldb.create</a>
 - <a href="#mldb.destroy">mldb.destroy</a>

<b>Document management</b>
 - <a href="#mldb.get">mldb.get</a>
 - <a href="#mldb.save">mldb.save</a>
 - <a href="#mldb.merge">mldb.merge</a>
 - <a href="#mldb.delete">mldb.delete</a> (aka mldb.remove)

<b>Search</b>
 - <a href="#mldb.collect">mldb.collect</a>
 - <a href="#mldb.list">mldb.list</a>
 - <a href="#mldb.keyvalue">mldb.keyvalue</a>
 - <a href="#mldb.search">mldb.search</a>
 - <a href="#mldb.structuredSearch">mldb.structuredSearch</a>

<b>ACID Transactions</b>
 - <a href="#mldb.begin">mldb.beginTransaction</a>
 - <a href="#mldb.commit">mldb.commitTransaction</a>
 - <a href="#mldb.rollback">mldb.rollbackTransaction</a>

<b>Utility functions</b>
 - <a href="#mldb.ingestcsv">mldb.ingestcsv</a>
 - <a href="#mldb.fast">mldb.fast</a>

##MLDB Function Details

<a name="mldb.init">#</a> mldb <b>Constructor</b>()

Lorem ipsum dolar sit amet
- - - -
<a name="mldb.create">#</a> mldb.<b>create</b>(callback_opt)

Creates a database with the options within this mldb instance. To set the options, call configure before you call create.
- - - - 
