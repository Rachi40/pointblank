Title: feat: import and export string lengths in contracts
Repository: posit-dev/pointblank, into main
Branch: feat/contract-string-lengths

---

# Summary

`import_contract()` skips `minLength` and `maxLength` with the warning that they have no Pointblank equivalent, but `col_vals_str_len()` does this check. `export_contract()` also leaves out `col_vals_str_len()` steps.

```python
import pointblank as pb
import polars as pl

schema = {
    "type": "object",
    "properties": {"country": {"type": "string", "minLength": 2, "maxLength": 2}},
}
imported = pb.import_contract(schema, format="json_schema")
print([(rule.method, rule.kwargs) for rule in imported.constraints])
# before: []
# now:    [('col_vals_str_len', {'columns': 'country', 'min_val': 2, 'na_pass': True}),
#          ('col_vals_str_len', {'columns': 'country', 'max_val': 2, 'na_pass': True})]

validation = pb.Validate(pl.DataFrame({"country": ["DE"]})).col_vals_str_len(
    columns="country", min_val=2, max_val=2
)
print(pb.export_contract(validation, format="json_schema")["properties"])
# before: {'country': {}}
# now:    {'country': {'minLength': 2, 'maxLength': 2}}
```

## Changes

- The JSON Schema, Frictionless, and ODCS adapters read and write `minLength` and `maxLength`. Each becomes a step of its own, like `minimum` and `maximum`.
- They're only read for strings. In Frictionless, they can also be for the number of items of a list. This still gives a warning, as does a length that isn't a whole number.
- If a column has several `col_vals_str_len()` steps, the strictest lengths are exported.
- `col_vals_str_len` can now be used in a `Contract`, since `ContractImport.to_contract()` needs it.
- The docstrings and the user guide are updated.

The new tests import the lengths in all three formats (and both ODCS versions), check a table with them, and export them again. I changed five existing tests that used `minLength` or `maxLength` as an example of a rule that can't be read.

# Related GitHub Issues and PRs

- Ref: none

# Checklist

- [ ] I understand and agree to the [Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/).
- [x] I have followed the [Style Guide for Python Code](https://peps.python.org/pep-0008/) as best as possible for the submitted code.
- [x] I have added **pytest** unit tests for any new functionality.

Assisted by Claude Code
