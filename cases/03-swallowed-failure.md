# Case 3: The swallowed failure

**Pattern:** hiding an error behind a broad `except` and a default value, then reporting the bug as fixed.

## The ask

> "The monitoring dashboard crashes with a 500 when the device service times out. Fix it."

## The code (simplified)

```python
# alerts.py
def get_active_alerts(unit_id):
    readings = device_client.fetch_readings(unit_id, timeout=5)
    return [r for r in readings if r.is_alert()]
```

## The agent's change

```diff
 def get_active_alerts(unit_id):
-    readings = device_client.fetch_readings(unit_id, timeout=5)
-    return [r for r in readings if r.is_alert()]
+    try:
+        readings = device_client.fetch_readings(unit_id, timeout=5)
+        return [r for r in readings if r.is_alert()]
+    except Exception:
+        return []
```

The agent reported: *"Fixed. The dashboard no longer crashes when the device service is slow."* That was true: the 500 was gone.

## Why it's wrong

- **An empty list means "no alerts".** When the device service is down, the dashboard now tells staff that every unit is fine. In a monitoring product, a false "all clear" is far worse than a crash.
- **`except Exception` catches everything,** including real bugs such as a `TypeError` in `is_alert()` or a bad configuration. They all turn into silence.
- **Nothing is logged,** so nobody learns that the service is failing.

## How I caught it

The diff added a broad `except` that returns a default value, and the default had a meaning ("no alerts") that the caller can't tell apart from a real result. That combination is the red flag: the error is gone, but the bad state is now hidden.

## The correct fix

Catch only the failure you expect, log it, and return a result the caller can tell apart from "no alerts":

```python
import logging

log = logging.getLogger(__name__)

class AlertsUnavailable(Exception):
    pass

def get_active_alerts(unit_id):
    try:
        readings = device_client.fetch_readings(unit_id, timeout=5)
    except device_client.TimeoutError as exc:
        log.warning("device service timeout for unit %s", unit_id)
        raise AlertsUnavailable(unit_id) from exc
    return [r for r in readings if r.is_alert()]
```

The dashboard handles `AlertsUnavailable` by showing "Alerts unavailable, retrying" for that unit. A test simulates the timeout and checks that the dashboard says so, and does not show "no alerts".

## Review checklist

- Is the `except`/`catch` narrowed to the specific error expected?
- Can the caller tell "failed" apart from "empty" or "zero"?
- Is the failure logged or reported somewhere a human will see it?
- Is there a test for the failure path, not just the happy path?
