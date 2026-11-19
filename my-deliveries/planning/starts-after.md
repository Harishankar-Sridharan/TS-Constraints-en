# Starts after

This constraint allows you to **chain visits**, ensuring that two visits are performed on the **same day by the same driver**.

The visit to which this constraint is applied will be scheduled **after the visit it is linked to**. If any visit in the chain cannot be scheduled, **none of the visits in the chain will be placed**.

If used, the value should correspond to the **Customer ID** of the visit to chain with.

**Format:** Integer (corresponding to Customer ID)

**Example:**

* Visit A has Customer ID 101
* Visit B has this constraint set to 101

In this case, Visit B will be scheduled **after Visit A on the same day by the same driver**.

**Depends on:** Customer ID\
**Incompatible with:** Visit frequency
