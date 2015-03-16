> [Home](https://github.com/mozilla/metrics-graphics#resources) ▸ [List of Options](List-of-Options#data) ▸ **Data**

## Data Options

<a name="data" href="Data#wiki-data">#</a> **data**

The data as an array of objects, for instance

```javascript
[{'date':new Date('2014-11-01'),'value':12},
{'date':new Date('2014-11-02'),'value':18}]
```

<a name="missing_is_zero" href="Data#wiki-missing_is_zero">#</a> **missing_is_zero**

If true and if the data object is a time series where the unit is no smaller than _days_, missing data points will be treated as zeros.

Possible values: {**false**, true}


<a name="missing_is_hidden" href="Data#wiki-missing_is_hidden">#</a> **missing_is_hidden**

If true and if the data object is a time series where the unit is no smaller than _days_, missing data points will shown as broken line segments.

Possible values: {**false**, true}


<a name="x_accessor" href="Data#wiki-x_accessor">#</a> **x_accessor**

The name of the element in the data that should be considered the x-accessor.

Possible values: {**date**, _string_}



<a name="y_accessor" href="Data#wiki-y_accessor">#</a> **y_accessor**

The name of the element in the data that should be considered the y-accessor.

Possible values: {**value**, _string_}