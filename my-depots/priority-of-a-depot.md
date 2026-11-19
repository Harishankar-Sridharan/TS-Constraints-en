# Priority of a Depot

This constraint allows you to **set a Depot as a priority** relative to other sites.

* If two Depots are **close to each other**, the system will prioritize the site with the **higher priority value**.
* If the Depots are **far apart**, the system will still consider the **priority value**, but also take into account the **distance** between the resource and the Depots.
* A depot with a higher value is considered a higher priority

**Format**: Number (Integer)

**Example:**

* Depot A has a priority value of `8` and Depot B has a priority value of `5`.
* If both Depots are nearby, the system will visit **Depot A first**.
* If Depot B is farther away, the system may still prioritize Depot A depending on the travel distance.
