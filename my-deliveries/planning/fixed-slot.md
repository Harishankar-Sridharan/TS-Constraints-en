# Fixed Slot

This constraint designates a **priority visit**, fixing the **resource, day, and time** of the visit if specified.

**Format:** Binary

* **0** – The visit is **not fixed**.
* **1** – The visit is **fixed** according to the specified conditions.

**Default value:** 1

**Depends on:**

* Opening time
* Visit duration

**Example:**

* A visit is scheduled with a priority flag set to 1, a start time of 09:00, and a duration of 2 hours.
* The system ensures that the assigned resource performs this visit **exactly at 09:00** for 2 hours, respecting the opening time.
