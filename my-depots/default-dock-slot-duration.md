# Default Dock Slot Duration

This constraint sets the **default dock slot duration in seconds** used when the depot does not define its own value. A dock slot is the time during which one vehicle occupies a dock to load or unload.

**Where to find it:** **Configuration** > **Vehicles & optimization** > **Calculation options**, in the **Default dock slot duration (s)** field. The value applies to every depot that has no dock slot duration of its own.

**Format:** Number of seconds

**Default value:** 0

**Example:** Default dock slot duration (s) - 1800 (30 minutes)

**Note:** A depot can define its own dock settings, which replace the default value for that depot.

**Related constraints:**

* [Default Dock Count](default-dock-count.md)
* [Max Consecutive Depots](max-consecutive-depots.md)
