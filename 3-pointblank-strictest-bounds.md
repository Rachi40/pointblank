Title: fix: export the strictest bounds when a column has several steps
Repository: posit-dev/pointblank, into main
Branch: fix/export-strictest-bounds

---

# Summary

If several steps of a contract set a bound for the same column, `export_contract()` writes the bound of the last step, even if an earlier one is stricter. The exported contract then allows values that the original one rejects:

```python
import pointblank as pb

contract = pb.Contract(
    name="staff",
    steps=[
        pb.Step("col_vals_ge", columns="age", value=18),
        pb.Step("col_vals_between", columns="age", left=0, right=120),
    ],
)
print(pb.export_contract(contract, format="json_schema")["properties"])
# before: {'age': {'minimum': 0, 'maximum': 120}}
# now:    {'age': {'minimum': 18, 'maximum': 120}}
```

The export now keeps the strictest bound, whatever the order of the steps. This is for the JSON Schema, Frictionless, and ODCS formats (dbt has no bounds). In ODCS v3.0, an exclusive bound is a second option next to the number, so of two equal bounds, the exclusive one is kept.

The new test exports the same steps in both orders to all three formats, and fails without the change.

# Related GitHub Issues and PRs

- Ref: none

# Checklist

- [ ] I understand and agree to the [Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/).
- [x] I have followed the [Style Guide for Python Code](https://peps.python.org/pep-0008/) as best as possible for the submitted code.
- [x] I have added **pytest** unit tests for any new functionality.

Assisted by Claude Code
