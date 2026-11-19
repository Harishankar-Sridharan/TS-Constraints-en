# Worked days 1 to 10

This constraint specifies all the **Worked Days** (up to 64 days) on which the time windows defined by the **Work Time** constraints apply.

\
**Format:** Character values.

Worked days can be entered individually (e.g., _1,4_), as integers (_1 to 64_), or using date ranges (e.g., _14/05/2016 => 17/07/2016_).

**Example 1:**

* _Worked days = 1,2,5_ (or _14/05/2016, 15/05/2016, 18/05/2016_) means the resource can perform visits on days 1, 2, and 5 of the planning period (or on the corresponding dates) within the time windows defined by the Work Time constraints.
* _Worked days = 1–5_ (or _14/05/2016 => 18/05/2016_) means the resource can perform visits on all days 1 to 5 of the planning period (or on all dates in the range) within the defined Work Time windows.

**Example 2:**\
A resource works:

* Mondays from 07:00 to 17:00
* Wednesdays from 09:00 to 18:00\
  Configuration:
* _Work time = 07:00–17:00_, _Worked days = 1_
* _Work time 2 = 09:00–18:00_, _Worked days 2 = 3_

**Example 3:**\
A resource works:

* Monday to Friday from 07:00 to 17:00
* Saturday from 09:00 to 12:00\
  Configuration:
* _Work time = 07:00–17:00_, _Worked days = 1–5_
* _Work time 2 = 09:00–12:00_, _Worked days 2 = 6_
