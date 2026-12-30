Title: fix: compare a date column with a datetime value as midnight
Repository: posit-dev/pointblank, into main
Branch: fix/date-column-datetime-value

---

# Summary

When a date column is compared with a datetime value, the time of the value is dropped. So `2024-03-02` isn't before `2024-03-02 12:00`, and it's even equal to it. The same comparison with a datetime column takes the date as midnight, so the two don't agree:

```python
import datetime

import pointblank as pb
import polars as pl

tbl = pl.DataFrame({"day": [datetime.date(2024, 3, 1), datetime.date(2024, 3, 2)]})
cutoff = datetime.datetime(2024, 3, 2, 12)

validation = (
    pb.Validate(tbl.with_columns(cutoff=pl.lit(cutoff)))
    .col_vals_lt(columns="day", value=cutoff)
    .col_vals_lt(columns="day", value=pb.col("cutoff"))
    .col_vals_eq(columns="day", value=cutoff)
    .interrogate()
)
print(validation.n_passed())
# before: {1: 1, 2: 2, 3: 1}
# now:    {1: 2, 2: 2, 3: 0}
```

A date is now midnight for values too. The value is still compared as a date, since not every backend can compare a date column with a datetime. For a value later than midnight, the rows with the same date count as being before it, and none of them is equal to it. This applies to the six comparison steps, `col_vals_between()`, and `col_vals_outside()`. Nothing changes for values at midnight or for datetime columns.

The new test covers all of these steps on Polars (eager and lazy), pandas (with `date` objects and with PyArrow), and PyArrow, and fails without the change. I also compared the results with Python's own datetime comparisons on these backends and DuckDB. On PySpark, I only checked these steps on a small table, as its tests can't run with my Java version.

# Related GitHub Issues and PRs

- Ref: none

# Checklist

- [ ] I understand and agree to the [Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/).
- [x] I have followed the [Style Guide for Python Code](https://peps.python.org/pep-0008/) as best as possible for the submitted code.
- [x] I have added **pytest** unit tests for any new functionality.

Assisted by Claude Code
