> [Wiki](Home) ▸ **API Reference**

##API Documentation

Below are all the functions available in the public API. Private API and internal methods are not covered. See the raw JS files for code comments on these.

##Conventions used in this document
Any variable with _opt in the name is optional. You can either not provide a value or provide undefined. mldb will introspect other variables to correctly deduce the required function. E.g. if no docuri_opt provided by callback_opt should be - if docuri_opt is a function, mldb correctly sets callback_opt to this.

 - mldb Constructor
 - mldb.configure
 - mldb.setLogger
 - mldb.exists
 - mldb.create
 - mldb.destroy
 - mldb.get
 - mldb.save
 - mldb.merge
 - mldb.delete (aka mldb.remove)
 - mldb.collect
 - mldb.list
 - mldb.keyvalue
 - mldb.search
 - mldb.structuredSearch
 - mldb.beginTransaction
 - mldb.commitTransaction
 - mldb.rollbackTransaction
 - mldb.ingestcsv
 - mldb.fast

<a name="mldb.init">#</a> mldb <b>Constructor</b>()

Lorem ipsum dolar sit amet

<a name="mldb.create">#</a> mldb.<b>create</b>(callback_opt)

Creates a database with the options within this mldb instance. To set the options, call configure before you call create.

