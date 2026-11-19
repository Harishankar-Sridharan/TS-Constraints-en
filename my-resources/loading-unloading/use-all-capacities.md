# Use all capacities

* When the option is set to **Disabled**, only the **Global capacity** is considered.
* When the option is set to **Enabled**, **all capacities**, including the Global capacity, are taken into account.

**Format:** Binary

**Example:**\
For a delivery of vegetables, the resource has the following capacities:

* Vehicle capacity 1: **150 kg** (carrots)
* Vehicle capacity 2: **50 kg** (pumpkins)
* Vehicle capacity 3: **100 kg** (potatoes)
* Global capacity: **200 kg**

If **Use all capacities = Disabled**, only the Global capacity of **200 kg** applies, and individual capacities are ignored. In this case, the resource can carry **30 kg of carrots, 60 kg of pumpkins, and 110 kg of potatoes**.

If **Use all capacities = Enabled**, all individual capacities and the Global capacity must be respected. The resource can then carry **50 kg of carrots, 50 kg of pumpkins, and 100 kg of potatoes**.
