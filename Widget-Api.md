> [Wiki](Home) ▸ **Widget Api**

##Widget API 

This document has been replaced by the [Core API](http://adamfowleruk.github.io/mljs/apidocs/core/index.html) page and the [Browser API](http://adamfowleruk.github.io/mljs/apidocs/widgets/index.html) page on github.io.

























This page describes the features present in the browser JavaScript Widget libraries built on top of the <a href="Api">Core MLDB API</a>.

##Conventions used in this document

All Widgets follow a common pattern. They all have a constructor that takes the string name of a HTML ID that already exists in the document. This is the parent element for the newly instantiated widget.

###Event Handling

All event management is done using instances of the Publisher class. This class has subscribe and unsubscribe methods, and is intended to handle one class of event only so that the receiver of the event does not have to worry about querying the type or data within an event. Widgets implement addEVENTCLASSListener(callback(event)) and removeEVENTCLASSListener(callback(event)) functions. For example, a searchbar widget has addResultsListener and removeResultsListener functions.

The convention used by widget functions that are designed to receive events follows the updateEVENTCLASS(json object) pattern. E.g. updateResults. This is not a hard and fast requirement yet. Note to use a wraper function when linking one of these methods to an addEventListener method - this is so that the value of javascript 'this' is set to the correct object.

##Widgets API

###Globals defined by widgets.js

<b>window.*</b>
 - <a href="#window.bubblesort">bubbleSort</a> - Bubblesort's an array of JSON objects based on the value at a specified path within each object (parent.child.value format)
 - <a href="#window.jsonExtractValue">jsonExtractValue</a> - Extracts a value at the specified JSON path from a JSON object (parent.child.value format)

<b>Array.prototype.*</b>
 - <a href="#array.swap">swap</a> - Swaps two items in an Array
 - <a href="#array.contains">contains</a> - Returns true if the Array contains the value specified
 - <a href="#array.position">position</a> - Returns the index of the object specified within an array

###Helper Classes in widgets.js

<b>com.marklogic.event.Event</b>
 - <a href="#event.init">Event Constructor</a> - Creates an instance of an event given the type string and data object

<b>com.marklogic.event.Publisher</b>
 - <a href="#publisher.init">Publisher Constructor</a> - Creates an instance of a Publisher object
 - <a href="#publisher.subscribe">subscribe</a> - Subscribe the given function to this Publisher's events
 - <a href="#publisher.unsubscribe">unsubscribe</a> - Unsubscribes the given function from this Publisher's events
 - <a href="#publisher.publish">publish</a> - Fires an event (any value, not necessarily an Event object) to the subscribers
 
###Helper Classes in widgets-search.js

<b>com.marklogic.widgets.options in widget-search.js - NB may be refactored in to mldb.js Core API</b>
 - <a href="#options.init">options Constructor</a> - Creates an instance of an options builder object. (Wraps an options JSON object)
 - <a href="#options.toJson">toJson</a> - Returns the JSON options object for use in MLDB and thus the REST API
 - <a href="#options.additionalQuery">additionalQuery</a> - Sets the additional query. I.e. restricts the results of any search that uses these options
 - <a href="#options.defaultCollation">defaultCollation</a> - Sets the default collation for subsequent calls to this object, returns this for chaining
 - <a href="#options.defaultSortOrder">defaultSortOrder</a> - Sets the default sort order for subsequent calls to this object
 - <a href="#options.defaultType">defaultType</a> - Sets the default index type for subsequent calls to this object, returns this for chaining
 - <a href="#options.defaultNamespace">defaultNamespace</a> - Sets the default index namespace for subsequent calls to this object, returns this for chaining
 - <a href="#options.rangeConstraint">rangeConstraint</a> - Adds a range constraint definition to the search options, returns this for chaining. Adds range index to sort options too.
 - <a href="#options.addConstraint">addConstraint</a> - Adds any valid constraint definition to the search options. Used by other constraint creation functions, returns this for chaining
 - <a href="#options.collectionConstraint">collectionConstraint</a> - Adds a collection constraint to the search options, returns this for chaining
 - <a href="#options.pageLength">pageLength</a> - Sets the default search page length for results (can be overridden by search parameters)
 - <a href="#options.transformResults">transformResults</a> - Sets the transform to use on the results ("raw" or "snippet" or custom (with ns and module specified))
 - <a href="#options.sortOrderClear">sortOrderClear</a> - Clears the sort order from the wrapped search options. (Defaults to score)
 - <a href="#options.sortOrderScore">sortOrderScore</a> - Sets the sort order to score
 - <a href="#options.sortOrder">sortOrder</a> - Sets the sort order to the specified XML element or JSON key, with optional direction and collation
 - <a href="#options.tuples">tuples</a> - Adds a tuples definition to the search options. 

<b>com.marklogic.widgets.query in widget-search.js - NB may be refactored in to mldb.js Core API</b>
 - <a href="#query.toJson">toJson</a> - Returns the query JSON object for use by the MLDB and thus REST API
 - <a href="#query.and">and</a> - creates an and-query JSON, and returns it
 - <a href="#query.or">or</a> - creates an or-query JSON, and returns it
 - <a href="#query.query">query</a> - copies properties from the provided JSON query in to the query wrapped by this object
 - <a href="#query.collection">collection</a> - create a collection query, and returns it
 - <a href="#query.georadius">georadius</a> - creates a geospatial radius query, and returns it

<b>com.marklogic.widgets.searchhelper in widget-search.js</b>
 - <a href="#searchhelper.processValueAll">processValueAll</a> - Processes a string to convert to a human readable form. Applies all of splitdash, splitunderscore, and camelcase
 - <a href="#searchhelper.processValue">processValue</a> - Processes a string to convert to a human readable form, applying the specified mode
 - <a href="#searchhelper.splitdash">splitdash</a> - Splits a string into multiple words using the - symbol as a delimiter, if mode is "all" or "splitdash"
 - <a href="#searchhelper.splitunderscore">splitunderscore</a> - Splits a string into multiple words using the _ symbol as a delimiter, if mode is "all" or "splitunderscore"
 - <a href="#searchhelper.camelcase">camelcase</a> - Takes each word in the string and makes the first letter uppercase (does not alter other letters)

###UI widgets

<b>com.marklogic.widgets.error in widgets.js</b>
 - <a href="#error.show">show</a> - Sets the error message and ensures the element is visible (does not have class of hidden)
 - <a href="#error.updateError">updateError</a> - Alias for show
 - <a href="#error.clear">clear</a> - Clears the error message and hides this widget (adds 'hidden' to element's class parameter)

<b>com.marklogic.widgets.searchbar in widget-search.js</b>
 - <a href="#searchbar.setCollection">setCollection</a> - Sets the collection to restrict all query results by. Passed as collection parameter to /v1/search
 - <a href="#searchbar.setDirectory">setDirectory</a> - Sets the directory to restrict all query results by. Passed as directory parameter to /v1/search
 - <a href="#searchbar.setOptions">setOptions</a> - Sets the search options object used by this searchbar
 - <a href="#searchbar.setOptionsName">setOptionsName</a> - Sets the search options object's name. This widget will persist the options before the first search occurs on this page refresh.
 - <a href="#searchbar.setDefaultQuery">setDefaultQuery</a> - Sets the default query (usually blank). Only affects the first time the widget is shown (not after each clear() call)
 - <a href="#searchbar.setConnection">setConnection</a> - Sets the underlying MLDB connection object to use for the search request(s)
 - <a href="#searchbar.clear">clear</a> - Clears the search bar of its current value. Does not execute the search.
 - <a href="#searchbar.execute">execute</a> - Executes the search with the value currently in the searchbar input box
 - <a href="#searchbar.setSortWord">setSortWord</a> - Sets the sort word used in this widget, as specified in the search options (usually "sort")
 - <a href="#searchbar.addResultsListener">addResultsListener</a> - Adds a function as a listener to Results events issued by this widget
 - <a href="#searchbar.removeResultsListener">removeResultsListener</a> - Removes a function from the listener to Results events issued by this widget
 - <a href="#searchbar.addSortListener">addSortListener</a> - Adds a function as a listener to Sort events issued by this widget
 - <a href="#searchbar.removeSortListener">removeSortListener</a> - Removes a function as a listener to Sort events issued by this widget
 - <a href="#searchbar.addFacetsListener">addFacetsListener</a> - Adds a function as a listener to Facet events issued by this widget
 - <a href="#searchbar.removeFacetsListener">removeFacetsListener</a> - Removes a function as a listener to Facet events issued by this widget
 - <a href="#searchbar.addErrorListener">addErrorListener</a> - Adds a function as a listener to Error events issued by this widget (connection or search options or search parameter errors)
 - <a href="#searchbar.removeErrorListener">removeErrorListener</a> - Removes a function as a listener to Error events issued by this widget
 - <a href="#searchbar.updateFacets">updateFacets</a> - Event target. Updates the searchbar value for a selected facet. Executes the search again.
 - <a href="#searchbar.updatePage">updatePage</a> - Event target. Reexecutes the search for the specified page index.
 - <a href="#searchbar.updateSort">updateSort</a> - Event target. Updates the searchbar value for the specified sort order. Executes the search again.
 - <a href="#searchbar.reset">reset</a> - Resets all search results, facets, and pages. Fires a null event to all listeners (except error).

<b>com.marklogic.widgets.searchfacets in widget-search.js</b>
 - <a href="#searchfacets.clear">clear</a> - Clears the entire facets widget of values
 - <a href="#searchfacets.setSizes">setSizes</a> - Sets the default number of top facet results shown, and amount shown when clicking 'more'
 - <a href="#searchfacets.setAllowShowAll">setAllowShowAll</a> - Sets whether the 'show all' link is shown when showing extended facet results
 - <a href="#searchfacets.addSelectionListener">addSelectionListener</a> - Adds a function as a listener to Selection events fired by this object
 - <a href="#searchfacets.removeSelectionListener">removeSelectionListener</a> - Removes a function as a listener to Selection events fired by this object
 - <a href="#searchfacets.updateFacets">updateFacets</a> - Event target. Updates the facets given the search Results (NOT facets) object provided. E.g. from search results
 - <a href="#searchfacets.updateSelectedFacets">updateSelectedFacets</a> - Event target. Updates the selected facets list. E.g. if typed manually in a search

<b>com.marklogic.widgets.searchresults in widget-search.js</b>
 - <a href="#searchresults.clear">clear</a> - Clears the shown results in this widget
 - <a href="#searchresults.updateResults">updateResults</a> - Event target. Displays the specified page of results
 - <a href="#searchresults.addSelectionListener">addSelectionListener</a> - Adds a function as a listener to Selection events fired by this object. E.g. title clicked
 - <a href="#searchresults.removeSelectionListener">removeSelectionListener</a> - Removes a function as a listener to Selection events fired by this object
 - <a href="#searchresults.addProcessor">addProcessor</a> - Adds a custom results processor to the list of those used during results display
 - <a href="#searchresults.removeProcessor">removeProcessor</a> - Removes a custom results processor
 - <a href="#searchresults.setProcessorPriority">setProcessorPriority</a> - Sets the processor priority (NOT USED)

<b>com.marklogic.widgets.searchpager in widget-search.js</b>
 - <a href="#searchpager.clear">clear</a> - Clears the pages and results count in this widget's display
 - <a href="#searchpager.updatePage">updatePage</a> - Event target. Updates the page size, page, start index and total values. Receives a full results object.
 - <a href="#searchpager.addPageListener">addPageListener</a> - Adds a function as a listener to Page events fired by this object
 - <a href="#searchpager.removePageListener">removePageListener</a> - Removes a function as a listener to Page events fired by this object

<b>com.marklogic.widgets.searchsort in widget-search.js</b>
 - <a href="#searchsort.addSelectionListener">addSelectionListener</a> - Adds a function as a listener to sort selection events fired by this object
 - <a href="#searchsort.removeSelectionListener">removeSelectionListener</a> - Removes a function as a listener to sort selection events fired by this object
 - <a href="#searchsort.updateSort">updateSort</a> - Event target. Updates the selected sort value based on the string value passed in (NOT IMPLEMENTED)
 - <a href="#searchsort.setOptions">setOptions</a> - Sets the search options object used to draw the total number of available sort options in this widget

<b>com.marklogic.widgets.searchpage in widget-search.js</b>
 - <a href="#searchpage.setOptions">setOptions</a> - Sets the search options object used by all widgets in this search page widget
 - <a href="#searchpage.execute">execute</a> - Executes a search in the searchbar widget contained by this widget
 - <a href="#searchpage.setConnection">setConnection</a> - Sets the underlying connection used by this widget (only the searchbar widget currently)
 - <a href="#searchpage.reset">reset</a> - Resets to blank all widgets contained in this search page widget

<b>com.marklogic.widgets.cooccurence in widget-cooccurence.js</b>
 - <a href="#cooccurence.setOptions">setOptions</a> - Sets the options object used by this co-occurence widget
 - <a href="#cooccurence.updateValues">updateValues</a> - Event target. Takes a search results object and uses the tuples values to display co-occurence results. Orders by frequency, descending

<b>com.marklogic.widgets.highcharts in widget-highcharts.js</b>
 - <a href="#highcharts.options">Property: options</a> - Sets the search options object used by this chart object
 - <a href="#highcharts.setAggregateFunction">setAggregateFunction</a> - Sets the aggregate function to be used (default: mean average)
 - <a href="#highcharts.setAutoCategories">setAutoCategories</a> - Specifies that category values should be calculated automatically from the results object
 - <a href="#highcharts.setSeriesSources">setSeriesSources</a> - Specifies the JSON path (parameter.valueparam format) of the series name, result category and value sources
 - <a href="#highcharts.updateResults">updateResults</a> - Event target. Updates the chart based on the specified results object (only those on the current page - use a large page length on your search)

<b>com.marklogic.widgets.kratu in widget-kratu.js</b>
 - <a href="#kratu.kratu">Property: kratu</a> - Access the underlying kratu object to specify custom parameters
 - <a href="#kratu.updateResults">updateResults</a> - Event target. Update the kratu display based on the specified results object (defaults to result content JSON, not summary (search time etc.) JSON)
 
- - - -
##window.* global functions

<a name="window.bubbleSort">#</a> window.<b>bubbleSort</b>(nodeurl,callback_opt)

Unsubscribes a nodeurl from all alerts. Uses Adam Fowler's (Me!) custom subscribe REST API resource and the Alerting framework.

- - - -
<a name="window.jsonExtractValue">#</a> window.<b>jsonExtractValue</b>(nodeurl,callback_opt)

Unsubscribes a nodeurl from all alerts. Uses Adam Fowler's (Me!) custom subscribe REST API resource and the Alerting framework.

- - - -
##Array.prototype.* instance function mixins

<a name="array.swap">#</a> Array.prototype.<b>swap</b>(nodeurl,callback_opt)

Unsubscribes a nodeurl from all alerts. Uses Adam Fowler's (Me!) custom subscribe REST API resource and the Alerting framework.

- - - -
<a name="array.contains">#</a> Array.prototype.<b>contains</b>(nodeurl,callback_opt)

Unsubscribes a nodeurl from all alerts. Uses Adam Fowler's (Me!) custom subscribe REST API resource and the Alerting framework.

- - - -
<a name="array.position">#</a> Array.prototype.<b>position</b>(nodeurl,callback_opt)

Unsubscribes a nodeurl from all alerts. Uses Adam Fowler's (Me!) custom subscribe REST API resource and the Alerting framework.

- - - -
##Event class in widgets.js

<a name="event.init">#</a> event.<b>init</b>(type,data)

Unsubscribes a nodeurl from all alerts. Uses Adam Fowler's (Me!) custom subscribe REST API resource and the Alerting framework.

- - - -
##Publisher class in widgets.js

<a name="publisher.init">#</a> Publisher <b>Constructor</b>(nodeurl,callback_opt)

Unsubscribes a nodeurl from all alerts. Uses Adam Fowler's (Me!) custom subscribe REST API resource and the Alerting framework.

- - - -
<a name="publisher.subscribe">#</a> Publisher.<b>subscribe</b>(nodeurl,callback_opt)

Unsubscribes a nodeurl from all alerts. Uses Adam Fowler's (Me!) custom subscribe REST API resource and the Alerting framework.

- - - -
<a name="publisher.unsubscribe">#</a> Publisher.<b>unsubscribe</b>(nodeurl,callback_opt)

Unsubscribes a nodeurl from all alerts. Uses Adam Fowler's (Me!) custom subscribe REST API resource and the Alerting framework.

- - - -
<a name="publisher.publish">#</a> Publisher.<b>publish</b>(nodeurl,callback_opt)

Unsubscribes a nodeurl from all alerts. Uses Adam Fowler's (Me!) custom subscribe REST API resource and the Alerting framework.

- - - -
##Search options class in widgets-search.js (will move to mldb.js soon)

<a name="options.init">#</a> options.<b>a</b>()

#

- - - -
<a name="options.toJson">#</a> options.<b>aa</b>()

#

- - - -
<a name="options.additionalQuery">#</a> options.<b>a</b>()

#

- - - -
<a name="options.defaultCollation">#</a> options.<b>a</b>()

#

- - - -
<a name="options.defaultSortOrder">#</a> options.<b>a</b>()

#

- - - -
<a name="options.defaultType">#</a> options.<b>aa</b>()

#

- - - -
<a name="options.defaultNamespace">#</a> options.<b>a</b>()

#

- - - -
<a name="options.rangeConstraint">#</a> options.<b>a</b>()

#

- - - -
<a name="options.addConstraint">#</a> options.<b>a</b>()

#

- - - -
<a name="options.collectionConstraint">#</a> options.<b>aa</b>()

#

- - - -
<a name="options.pageLength">#</a> options.<b>a</b>()

#

- - - -
<a name="options.tranformResults">#</a> options.<b>a</b>()

#

- - - -
<a name="options.sortOrderClear">#</a> options.<b>a</b>()

#

- - - -
<a name="options.sortOrderScore">#</a> options.<b>aa</b>()

#

- - - -
<a name="options.sortOrder">#</a> options.<b>a</b>()

#

- - - -
<a name="options.tuples">#</a> options.<b>a</b>()

#

- - - -
##Structured search query builder class in widgets-search.js (will move to mldb.js soon)

<a name="query.toJson">#</a> query.<b>toJson</b>()

#

- - - -
<a name="query.and">#</a> query.<b>and</b>()

#

- - - -
<a name="query.or">#</a> query.<b>or</b>()

#

- - - -
<a name="query.query">#</a> query.<b>query</b>()

#

- - - -
<a name="query.collection">#</a> query.<b>collection</b>()

#

- - - -
<a name="query.georadius">#</a> query.<b>georadius</b>()

#

- - - -
##Search helper class in widgets-search.js

<a name="searchhelper.processValueAll">#</a> searchhelper.<b>a</b>()

#

- - - -
<a name="searchhelper.processValue">#</a> searchhelper.<b>a</b>()

#

- - - -
<a name="searchhelper.splitdash">#</a> searchhelper.<b>a</b>()

#

- - - -
<a name="searchhelper.splitunderscore">#</a> searchhelper.<b>a</b>()

#

- - - -
<a name="searchhelper.camelcase">#</a> searchhelper.<b>a</b>()

#

- - - -
##Error UI Widget in widgets.js 

<a name="error.show">#</a> error.<b>show</b>()

#

- - - -
<a name="error.updateError">#</a> error.<b>updateError</b>()

#

- - - -
<a name="error.clear">#</a> error.<b>clear</b>()

#

- - - -
##Search Bar in widget-search.js 

<a name="searchbar.setCollection">#</a> searchbar.<b>a</b>()

#

- - - -
<a name="searchbar.setDirectory">#</a> searchbar.<b>a</b>()

#

- - - -
<a name="searchbar.setOptions">#</a> searchbar.<b>a</b>()

#

- - - -
<a name="searchbar.setOptionsName">#</a> searchbar.<b>a</b>()

#

- - - -
<a name="options.setDefaultQuery">#</a> options.<b>a</b>()

#

- - - -
<a name="options.setConnection">#</a> options.<b>a</b>()

#

- - - -
<a name="options.clear">#</a> options.<b>a</b>()

#

- - - -
<a name="options.execute">#</a> options.<b>a</b>()

#

- - - -
<a name="options.">#</a> options.<b>a</b>()

#

- - - -
<a name="options.">#</a> options.<b>a</b>()

#

- - - -
<a name="options.">#</a> options.<b>a</b>()

#

- - - -
<a name="options.">#</a> options.<b>a</b>()

#

- - - -


 
 