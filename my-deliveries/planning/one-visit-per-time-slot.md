# One visit per time slot

This option enables the **repetition of a visit** for each available time slot.

**Format:** Binary

* If set to **1**, the resource **returns to the depot** between repetitions.
* If set to **0** (default), the resource does **not return to the depot** between repetitions.

**Example:**

* A visit has 3 time slots during the day.
* If this constraint is set to `1`, the resource will perform the visit **three times**, returning to the depot **after each visit**.

