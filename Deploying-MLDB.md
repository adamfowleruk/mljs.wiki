MLDB was originally designed to execute within a Node.JS server environment. Since this first version (0.2 and 0.4) in Dec 2012 and Feb 2013 I have added (in 0.6 in Apr 13) in-browser execution support too.

## Node.JS execution

MLDB was originally developed as an event driven REST server wrapper for Node.JS applications. The idea being I wanted to create a server process to act as a Jabber IM client bot. As a user of IM I befriended this bot and sent it messages to execute searches and receive the results in an IM message.

I then extended this to act as an alerting gateway and provide a HTTP server to a HTML5 + WebSockets app. The Node.JS server provided lightweight business level (find me manual documents) REST functions for the HTML5 app, and used MLDB internally to execute the relevant database functions (search).

To use MLDB within a Node.JS app you can just use npm to install it - npm install mldb. Then just require 'mldb' and create a connection and execute functions. All are non blocking, following Node.JS best practice and conventions.

Sensible defaults are used such that a default install of MarkLogic V6+ should work instantly with your Node.JS application with no configuration options set in the MLDB connection - defaults in MLDB are for a default install.

## In browser execution

The core MLDB.js file detects whether it is running in a browser (with a window.* object) or NodeJS. If in a browser, it attempts to detect the presence of any communication wrapper libraries. Firstly jQuery, then Prototype.js, and then falls back to the browser's own XmlHttpRequest object support.

This is handled transparently except if the mldb-<wrappername>.js file isn't included in a script include tag, you will see a fatal error message in the JavaScript console. I may include these in the core mldb.js file in the future.

To install MLDB in the browser, just copy the MLDB.js file (and supporting JS files) and CSS files (if using widgets) in to your MarkLogic REST server's modules database. For an easier time, download Roxy and create a 'hybrid' roxy and REST server app. Edit the config.xqy file to set this new app up. Running ml bootstrap local will create a REST server instance. Then running ml deploy local modules will install the Roxy code and your MLDB code to the REST server ready for testing. Easy!

Alternatively you can use a WebDav server in MarkLogic to upload your HTML files and the MLDB.js and css files to your MarkLogic REST server, if you don't intend on using Roxy. (boo, boring!)

You now just need to include those in your webpage using script and link rel tags. Then just execute a page setup function (using a JavaScript enclosure like a good little coder!) that creates the MLDB db connection, and instantiates any widgets as required. (Check out the searchpage widget for a search app in two lines of code!)
