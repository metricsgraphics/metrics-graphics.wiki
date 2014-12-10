> [Home](https://github.com/mozilla/metrics-graphics#quick-start-guide) ▸ [List of Options](List-of-Options#data) ▸ **Data**

## Data Options

<a name="data" href="Chart#wiki-data">#</a> **data**

The data as an array of objects, for instance

```javascript
[{'date':new Date('2014-11-01'),'value':12},
{'date':new Date('2014-11-02'),'value':18}]
```

<a name="missing_is_zero" href="Chart#wiki-missing_is_zero">#</a> **missing_is_zero**

If true and if the data object is a time series, missing data points will be treated as zeros.

Possible values: {**false**, true}


<a name="x_accessor" href="Chart#wiki-x_accessor">#</a> **x_accessor**

The name of the element in the data that should be considered the x-accessor.

Possible values: {**date**, _string_}



<a name="y_accessor" href="Chart#wiki-y_accessor">#</a> **y_accessor**

The name of the element in the data that should be considered the y-accessor.

Possible values: {**value**, _string_}