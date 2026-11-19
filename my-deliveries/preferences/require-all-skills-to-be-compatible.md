# Require all skills to be Compatible

When the **Compatibility with the resources** constraint is applied (especially with multiple values), this setting allows you to specify whether **only one** characteristic from the list is sufficient or if **all** listed characteristics are required.

**Format:** Binary

* **0** – Only one characteristic from the list is required.
* **1** – All characteristics in the list are required.

**Default value:** 1

**Example:**\
If a visit can be performed by a resource that meets **any one** of the listed characteristics, set the value to `0`.\
If the visit requires a resource to meet **all** characteristics in the list, leave the value as `1`.
