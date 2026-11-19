# Lunch break

These constraints are used to define the resource’s lunch break.

**Format:** HH:MM

**Start:** Specifies the earliest time at which the resource may begin their lunch break.

**End:** Specifies the latest time by which the lunch break must be completed. When this constraint is used, the lunch break defined by the _Duration_ must occur entirely within the Start–End time window.

**Duration:** Indicates the length of the lunch break. This duration is treated as break time, not working time, and is therefore deducted from the total working hours defined for the day.

<figure><img src="../../.gitbook/assets/msedge_BoylAOQPxW.png" alt=""><figcaption></figcaption></figure>

Example 2:

A resource with:\
**Start time** = 09:00;\
**Finish time** = 18:00;\
**Lunch time** = 01:00;\
will be able to work (and fulfill visits) during a period of 8 hours (= 18 – 9 – 1).
