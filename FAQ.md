#Frequently Asked Questions

## Table of contents 
### How can I use !IneChart?

At this time, the project is in beta version. At this time we have only a few examples in the wiki, and a 0.3 versioned compiled jar. For the newest revision, just check out the source code from SVN.

### What is GWT? 

Google Web Toolit (GWT) is a web application framework. You can develop rich AJAX client-server applications with it. [http://code.google.com/intl/hu/webtoolkit/ More]

### In which things is !IneChart different from other charting tools? 

It is designed to display large number of data fast. The display of the data can be dynamically changed. That means that the scale and the display interval can be modified in runtime.

IneChart is very customizable, You can set a lot of things related with the apperance. 
You can use ingoing and outgoing events.

### I use !AbsolutePanel for the charts, but GWT freezes out. Why? 

If you use an !AbsolutePanel, you have to set it's size with the setPixelSize(int width, int height) method, right after the instantiating.

### Charts are not displayed in IE7, IE8 =

In these browsers !IneChart uses !ExplorerCanvas (excanvas.js) to draw graphics. It is important in this case, to call the update() method on a chart only after it has been added to the document.