# End at last visit

**This value determines whether the resource ends their route at the last visit or at their geolocated address.**\
It affects how the total route cost and distance are calculated.

* If **Disabled**, the route cost is calculated up to the resource’s return to their geolocated address.
* If **Enabled**, the route cost is calculated only up to the last visit.

**Default Value:** Disabled

**Note:**\
If the **Last Stop at Depot** constraint is enabled, the route is considered finished at the designated reloading site, regardless of this setting.

**Format:** Yes / No

**Example**: End at last visit - No

<figure><img src="../../.gitbook/assets/msedge_ZecNEZYl7o.png" alt=""><figcaption></figcaption></figure>
