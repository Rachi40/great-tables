feat: color dates, datetimes, times and durations with data_color()

# Summary

`data_color()` raises an error for a column of dates, datetimes, times or durations. That's also the case when it's called for the whole table, so one date column is enough for `GT(df).data_color()` to fail:

```python
from datetime import date
import polars as pl
from great_tables import GT

df = pl.DataFrame({"due": [date(2024, 1, 1), date(2024, 3, 1), date(2024, 12, 1)]})
GT(df).data_color(palette=["white", "red"])
# ValueError: Invalid column type provided (due). Please ensure that all columns are either numeric or strings.
```

These values have an order and distances, so this change spreads them along the palette as it does numbers, from the earliest (or shortest) to the latest (or longest). `domain=` and `midpoint=` take values of the same type, or their ISO 8601 text, for instance to center a diverging palette on a due date:

```python
GT(df).data_color(palette=["red", "white", "blue"], midpoint=date(2024, 6, 1))
```

Some details:

- Dates and datetimes can be mixed, a date being its midnight. Datetimes with and without a time zone can't, as Python can't compare them.
- A `domain=` or `midpoint=` of another type than the values raises a `TypeError` that names both.
- A spec has dates as text, so `to_spec()` and `GT.from_spec()` work with these arguments too. The spec's schema has them as strings.
- An interactive table that recolors its cells from the rows shown (`i_cols_controls(data_color="recompute")`) does so for these columns too.
- `col_numeric()` and `col_bin()` still take only numbers.

# Related GitHub Issues and PRs

None that I found.

# Checklist

- [ ] I understand and agree to the [Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/).
- [x] I have followed the [Style Guide for Python Code](https://peps.python.org/pep-0008/) as best as possible for the submitted code.
- [x] I have added **pytest** unit tests for any new functionality.

Assisted by Claude Code
