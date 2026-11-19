# Maximum spacing before visit

This constraint defines the **maximum allowed time gap** between two chained visits.

**Format:** HH:MM

**Technical field name:** `tsOrderBeforeMaxTimeSpacing`

**Depends on:** Starts after

**Example:**

* Visit A and Visit B are chained.
* Maximum spacing between them is set to `01:30:00`.

In this case, **Visit B must start within 1 hour 30 minutes after Visit A**; otherwise, the chain cannot be scheduled.
