> [Home](https://github.com/mozilla/metrics-graphics#resources) ▸ [Convenience Functions](Convenience-Functions)

<a name="mg-convert-date" href="Convenience-Functions#wiki-mg-convert-date">#</a> MG.convert.**date**(_data_, _accessor_[, _format_])

Converts a data object's values from strings to javascript Date objects that can then be plotted. The function parses ``%Y-%m-%d``-styled timestamps by default. An optional third argument allows one to specify an alternative style, per the formats defined here: https://github.com/mbostock/d3/wiki/Time-Formatting.


<a name="mg-convert-number" href="Convenience-Functions#wiki-mg-convert-number">#</a> MG.convert.**number**(_data_, _accessor_)

Converts a data object's values from strings to numbers.
