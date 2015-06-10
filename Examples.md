On this page you can find a few examples for creating charts, using !IneChart.

##Live demo
If you want to see the Inechart in action go to the [http://maps.gpspositions.net/IneChartingShowCase demo site].

##Initial chart

With the following code, you can initialize a simple example.
The !DataTranslator class is used for generate random data, for testing. It could be found in the !IneChartingTest project, which will be downloadable later. If You don't use thi class, you have to give the datas in an other way.

Insert to your gwt.xml the following line:
`<inherits name='com.inepex.inecharting.IneCharting'/>`
The following code to your onModuleLoad method:
```
 @Override
 public void onModuleLoad() {

        //DataTranslator is only for testing purposes!
	TreeMap<Double, Double> data = DataTranslator.generateRandomDataForChart();
	IneChartProperties properties = new IneChartProperties();
	properties.setChartCanvasWidth(500);
	properties.setChartCanvasHeight(280);
	properties.setChartCanvasTopPaddingPercentage(5);
	properties.setDefaultViewportPosition(data.firstKey(), data.lastKey());
	
	IneChart chart = new IneChart(properties);
	chart.addCurve(new Curve("TEST", data));
		
	RootPanel.get().add(chart);
}```


!IneChart needs to be instantiated with a properties object. This should be an instance of IneChartingProperties. You can set the size of the canvas, padding and default viewport position.
After those, you can add curves to the chart.

##Set the chart's display properties

You can set how your points, axises, curves and shapes should look.
We use the Shape-/Axis-/PointDrawingInfo and !CurveDrawingPolicy classes. This example is about setting the default !PointDrawingInfo. 
First, you have to add a state. State can be one of the followings: VISIBLE, ACTIVE, FOCUSED and INVISIBLE. The lines below describe the FOCUSED state.  It means that the focused point will be an ellipse with black, 2 pixels width stroke color, red fill color (with 0.5 opacity) and the height/width of the point will be 8 pixels.

```
properties.addDefaultPointDrawingInfo(State.FOCUSED, //if point is focused`
                                      new PointDrawingInfo( `
		                      "black", //stroke Color`
		                      2, //stroke width`
		                      "red", //fill color`
		                      0.5, //fill opacity`
		                      true, //has fill?`
		                      PointType.ELLIPSE, // point shape`
		                      8, //point width in px`
		                      8)); //point height in px`
```
##Simple line chart with random generated data

This picure is about a simple chart made with !IneChart, filled with random data.
This chart has no fill, rectangle, red points, and blue line.

http://inechart.googlecode.com/files/randomlinechart.jpg

##Scrolling the chart

One of many good things in !IneChart is the scrollable viewport. If you have a lot of data, but only a small space for visualize it, you will find it very useful.
Here we set up an example to show how it's working.
First of all, we make an AbsolutePanel for the chart and the scrollbar.
```
AbsolutePanel ap = new AbsolutePanel();
//Don't forget to set the absolutepanel's size (in pixels)!
ap.setPixelSize(chartWidth+100, 600);
```
In a previous example, we have shown how to create a single chart, with properties. If you want check it out above.
```
// here we create the chart with the predefined properties (not shown in this example).
IneChart chart = new IneChart(properties);
```
Now we need a !CustomHorizontalScrollbar object. Here is how you should do that.
```
CustomHorizontalScrollBar sb = new CustomHorizontalScrollBar(
	new Button("<") // this widget will be the left arrow
	, new Button(">") // this will be the right one
	, new Button("!") // this is the slider
	, new Label("background widget for scrollbar....") // That's the background area 
	, 20 // height
	, prevPos // slider position
	, chartToSB(viewportMax) - chartToSB(viewportMin) // slider width
	, 20 // arrow buttons' width
	, chartWidth // the sliderarea's width
	, 1 // pixelstep
	, this); // object implementing CustomHorizontalScrollBarParent interface
```
After that, you have to add both chart and scrollbar to the absolutepanel.
``` 
ap.add(chart, 20, 0);
ap.add(sb, 0, 385);
```
This method is declared in the interface !CustomHorizontalScrollBarParent. In our example, the testing class is implementing it. You have to add the implementig object to the scrollbar, that's the last parameter 'this' in it's constructor.
```
@Override
public void scrollBarMoved(int newPosition) {
	chart.moveViewport(sbToChart(newPosition) - sbToChart(prevPos));
	prevPos = newPosition;
}
```
Here are two help methods, which changes from scrollbar to chart and vice versa
```
private double sbToChart(int sbPos){
	double unit =  (dataTo - dataFrom) / (double)chartWidth;
	return unit * sbPos;
}
	
private int chartToSB(double chartX){
	double unit = chartWidth / (double)(dataTo - dataFrom);
	return (int) (unit * chartX);
}
}}}
After those, we should see something like this:
http://inechart.googlecode.com/files/scrollbarExample.png