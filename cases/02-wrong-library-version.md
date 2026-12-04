# Case 2: The API from the wrong version

**Pattern:** idiomatic code for a library version the project doesn't use.

## The ask

> "In `report.py`, add a summary row with the totals to the end of the monthly report DataFrame."

The project pins `pandas>=2.1` in `requirements.txt`.

## The agent's change

```diff
 def build_monthly_report(df):
     totals = df[["visits", "minutes"]].sum()
+    summary = {"clinic": "TOTAL", "visits": totals["visits"], "minutes": totals["minutes"]}
+    df = df.append(summary, ignore_index=True)
     return df
```

It reads naturally. `DataFrame.append` was the standard way to do this for years, and it appears all over tutorials and Stack Overflow answers.

## Why it's wrong

`DataFrame.append` was deprecated in pandas 1.4 and **removed in pandas 2.0**. On this project the line raises:

```
AttributeError: 'DataFrame' object has no attribute 'append'
```

The report job wasn't covered by a test, so the error would only have appeared at runtime, when the monthly report ran.

## How I caught it

The method looked familiar but out of date. I checked the version in `requirements.txt` against the pandas changelog. Agents learn from years of code written for older versions, so "looks idiomatic" is not evidence that a call works with the installed version.

## The correct fix

```python
import pandas as pd

def build_monthly_report(df):
    totals = df[["visits", "minutes"]].sum()
    summary = pd.DataFrame([{"clinic": "TOTAL", "visits": totals["visits"], "minutes": totals["minutes"]}])
    return pd.concat([df, summary], ignore_index=True)
```

I also added a small test that builds a report from a two-row DataFrame, so a removed or changed API fails in CI and not in production.

## Review checklist

- Check every third-party call against the version in the lockfile or requirements, not against memory.
- Be most suspicious of APIs that changed in a recent major release (pandas 2, Pydantic 2, SQLAlchemy 2, React 18/19).
- If the code path has no test, ask for one that exercises the new call.
