Title: fix: read JSON Schema properties with several types
Repository: posit-dev/pointblank, into main
Branch: fix/json-schema-several-types

---

# Summary

A property in a JSON Schema can have a list of types, and a value of any of them is valid. `import_contract()` only reads the first type, so valid tables fail the check of the column schema:

```python
import pointblank as pb
import polars as pl

schema = {
    "type": "object",
    "properties": {
        "id": {"type": "integer"},
        "code": {"type": ["integer", "string"]},
        "score": {"type": ["integer", "number"]},
    },
}
tbl = pl.DataFrame({"id": [1, 2], "code": ["A1", "7"], "score": [0.5, 2.0]})

imported = pb.import_contract(schema, format="json_schema")
print(imported.columns)
print(imported.to_validate(tbl).interrogate().all_passed())
# before: [('id', 'Int64'), ('code', 'Int64'), ('score', 'Int64')]
#         False
# now:    [('id', 'Int64'), ('code', None), ('score', 'Float64')]
#         True
```

- `integer` and `number` together are now read as `number`, since every integer is a number.
- For other combinations, the type of the column isn't checked, and a warning says so. The other rules of the property are still imported.
- Nothing changes for a single type, with or without `null`.

The new tests cover these cases. Those for several types fail without the change.

# Related GitHub Issues and PRs

- Ref: none

# Checklist

- [ ] I understand and agree to the [Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/).
- [x] I have followed the [Style Guide for Python Code](https://peps.python.org/pep-0008/) as best as possible for the submitted code.
- [x] I have added **pytest** unit tests for any new functionality.

Assisted by Claude Code
