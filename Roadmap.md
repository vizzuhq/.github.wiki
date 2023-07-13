## Planned Core features

* Multi-chart support:
  * multiple charts on the same canvas
  * common dataset for multiple charts
  * Nested chart support (complete chart inside chart marker, e.g. scatter-plot with piecharts as markers)
* Data:
  * Various data aggregation methods (min, max, mean, sum, sumif(filter), deviance, ...)
  * Time-series handling (auto-detection of time/date data series, aggregate by day/month/etc)
  * Database interface/data binding
* Animation: 
  * staggering
  * support animation between charts that use different data series
* Legend 
  * layout positioning options
  * item sorting
* Plot
  * Map support
  * Spline support on line/area charts
  * Multiline text support
  * Mouse zoom/scroll
  * Permanent marker selection
* Axis:
  * Multi-axis support
  * Logarithmic axis scale
  * Function as min/max range
  * configurable axis guide steps
* Rendering
  * OpenGL(WebGL) rendering
  * [Skia](https://skia.org/) library rendering
  * SVG rendering
* Accessibility support

## Planned Addons (JS)
* UI Widgets
  * (Video-like) player bar
  * Presentation control bar
  * Range selector bar
  * Style editor widgets (for axis, plot, marker, ...)
* APIs/API extensions
  * WebComponent
  * Presets (for common chart types e.g. bar, pie, ...)
  * Suggestion API (auto chart type selection based on use case: comparison, composition, relationship, distribution)
  * Analist API (drilldown, aggregate, split, stack)
  * Templates
    * racing bar chart
    * scrollytelling template
* Data
  * CSV input
  * JSON-stat input
  * Apache Arrow input
* Export
  * Video export
  * Gif export
  * SVG export
* Style
  * Themes (dark,light,contrast,...)

## Planned bindings/integrations

* Python binding
* Jupyter notebook integration
* C++ Skia widget

## Planned Examples/Howtos
* Scaleable/responsive chart
* Filtering values with combobox
* Filtering datetime values with slider
* Putting captions on the chart
