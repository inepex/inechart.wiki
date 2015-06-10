# Introduction

IneChart provides an easy way to create dynamic charts in GWT projects. 

IneChart was originally created for displaying data from GPS tracking. ([AboutUs Read more about our story]). 

Usually, the the number of displayable and dense values are very high. For example if you want to display a one month interval, with a low 5 sec sampling rate and 6 hours driving on one day, it will be about 12 `*` 60 `*` 6 `*` 30 = 129600 dots on the screen. They are hard to distinguish from each other.

The problem is that every point of the discrete values should be distinguishable. That is why zooming and scrolling through a long interval must be easily done.

*Get started:* [GettingStarted Getting Started] <br>
*See it in action:* [Examples Examples/Demo/Showcase]<br>
*Search in Javadoc:* [https://inechart.googlecode.com/svn/trunk/IneCharting/doc/index.html Javadoc]
----
## Features 
 * distinguish the plot area and the viewport
   Plot area is the whole area, where the data is logically displayed.
   In other words, the domain `*` codomain rectangle.
   The viewport is the area, that you see from the chart on your screen.
   Displaying only the visible points and precalculations makes the framework faster.

   http://inechart.googlecode.com/files/plotViewPort.png

 * scrolling the horizontal axis fast
   User can scroll through the plot area with the viewport

 * zooming on the horizontal axis
   User can resize the viewport's width

 * mark points on the curve
   User can mark the point of the curve

 * chart dependent precalculation options
   The user can set the calculation time of the visualized points.
   For exaple: calculate point when they are in the viewport or calculate the chart's points for the whole plot area

 * multiple curves
   More curves can be added or removed dynamically to/from the plot area.
 * event handling
   The chart registers to an event bus, and fires or handles events through it.
 * handles large number of displayable data
 * Discrete data can be visualized in more ways
   * solid line
   * solid line with more dot types

 * uses GWT graphics library and own displaying engine


##Available Charts
 * line
 * bar
 * pie

##Requirements
 * developer IDE (Eclipse recommended)
 * gwt 2.0 or higher