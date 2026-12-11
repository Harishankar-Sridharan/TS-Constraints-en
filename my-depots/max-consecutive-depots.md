# Max Consecutive Depots

This constraint sets the **maximum number of consecutive depots** that a resource can visit within the same tour. If your vehicles need to pass through different depots depending on the type of goods to be loaded or unloaded, increase this value to allow the engine to schedule multiple consecutive stops at different depots within the same tour.

For example, a vehicle loads fresh products at one depot and dry products at a second depot before it starts its visits: set the value to **2**.

**Where to find it:** **Configuration** > **Vehicles & optimization** > **Calculation options**. The value applies to all the optimizations of the account.

**Format:** Number

**Default value:** 1

**Example:** Max consecutive depots - 2

**Note:** This feature significantly increases the optimization time. Keep the value low: **2** works, while **3** or more does not give results and makes each optimization much longer.

**Related constraints:**

* **Reload/Unload**: Lets a resource go back to a depot during the tour. See [Reload/Unload](../my-resources/loading-unloading/reload-unload.md).
* **Assign Resources**: The resources that can use a depot. See [Assign Resources](assign-resources.md).
* **Default dock count** and **Default dock slot duration (s)**: The dock settings used when a depot does not define its own values. See [Default Dock Count](default-dock-count.md) and [Default Dock Slot Duration](default-dock-slot-duration.md).
