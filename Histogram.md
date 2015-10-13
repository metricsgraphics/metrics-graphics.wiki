> [Home](https://github.com/mozilla/metrics-graphics#resources) ▸ [List of Options](List-of-Options#histogram) ▸ **Histogram Options**

## Histogram Options

<a name="bar_margin" href="Histogram#wiki-bar_margin">#</a> **bar_margin**

The margin between bars.

Possible values: {**1**, _number_}


<a name="binned" href="Histogram#wiki-binned">#</a> **binned**

Specifies whether the histogram data is already binned. If not, we use [d3.histogram.layout](https://github.com/mbostock/d3/wiki/Histogram-Layout#histogram), which defaults to Sturges' formula.

Possible values: {**false**, true}


<a name="bins" href="Histogram#wiki-bins">#</a> **bins**

The number of bins to use. This is passed through to the underlying graph's [histogram.bins](https://github.com/mbostock/d3/wiki/Histogram-Layout#bins) property.

Possible values: {**null**, _number_ | _thresholds_ | _threshold_function_}