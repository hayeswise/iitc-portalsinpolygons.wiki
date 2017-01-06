# Topics

* [Your Own Portal Lists](#your-own-portal-lists)
* [Using Non-display Functions](#using-non-display-functions)

# Your Own Portal Lists
There are a couple of different ways to create your own portal lists.
<blockquote>
The function behind the "Portals In Map" control uses functions from the "show list of portals" IITC plugin that have been generalized to facilitate customized lists. In fact, the function behind the "Portals in Polygons" control uses the  
customization approach described below.
</blockquote>
For example, if you want to list out hubs within the bounds of the current map, you could do something like this:

```
    // Base context for plugin.
    window.plugin.listhubs = function () {};

    // The keepPortalCallback function passed to getPortalsInMapBounds().
    window.plugin.listhubs.isHub = function (portal) {
        var NUM_LINKS_FOR_HUB = 6;
        return (window.getPortalLinksCount(portal.options.guid) >= NUM_LINKS_FOR_HUB);
    };

    // Get the portals that are hubs
    window.plugin.listhubs.getHubs = function () {
        return window.plugin.portalsinpolygons.getPortalsInMapBounds(window.plugin.listhubs.isHub);
    };

    // Function to be called from the control (link) in the toolbox (or elsewhere).
    window.plugin.listhubs.displayHubs = function () {
        window.plugin.portalsinpolygons.displayPortals(window.plugin.listhubs.getHubs, "List Hubs");
    };

    // Setup function called by IITC.
    window.plugin.listhubs.setup = function init() { // If your setup is named something else, change the assignment in var setup = ... below.
        if (typeof window.plugin.portalsinpolygons == 'undefined') {
            var msg = 'IITC plugin "List Hubs" requires IITC plugin "Portals-in-Polygons".';
            console.warn(msg);
            alert(msg);
            //return;
        }
        var controls = '<a id="listhubs-control" onclick="window.plugin.listhubs.displayHubs();false;" title="Display a list of hubs.">List Hubs</a>';
        jQuery("#toolbox").append(controls);

        // Delete setup function so that it is not run again.
        delete self.setup;
    };

```

If you wanted a "List Portals (no filter)" function that behaved like the standard "Portals list" functionality from the "show list of portals" plugin, you could do something like this:

```
// Base context for plugin.
window.plugin.simplelistportals = function () {};
//Sample plugin property/attribute.

// Get the portals in the map without filtering any out.
window.plugin.simplelistportals.getUnfilteredPortals = function () {
    var isFiltered = false;
    return window.plugin.portalsinpolygons.getPortalsInMapBounds(isFiltered);
};

// Function to be called from the control (link) in the toolbox (or elsewhere).
window.plugin.simplelistportals.displayPortalsNoFilters = function () {
    window.plugin.portalsinpolygons.displayPortals(window.plugin.portalsinpolygons.getUnfilteredPortals, "List Portals");
};

// Setup function called by IITC.
window.plugin.simplelistportals.setup = function init() { // If your setup is named something else, change the assignment in var setup = ... below.
	if (typeof window.plugin.portalsinpolygons == 'undefined') {
		var msg = 'IITC plugin "Simple List Portals" requires IITC plugin "Portals-in-Polygons".';
		console.warn(msg);
		alert(msg);
		//return;
	}
	var controls = '<a id="simplelistportals-ListPortals" onclick="window.plugin.simplelistportals.displayPortalsNoFilters();false;" title="Display a list of hubs.">List Portals</a>';
	jQuery("#toolbox").append(controls);

	// Delete setup function so that it is not run again.
	delete self.setup;
};
```

If you wanted to combine the "Portals in Polygons" with the `isHub()` filter for a "Hubs in Polygons" function, you could accomplish this using the same techniques as above, but use the `windows.plugin.portalsinpolygon.getContainedPortals()` function to get the portals.

# Using Non-display Functions
The functions `getPortalsInMapBounds` and `getContainedPortals` may be useful for applications other than displaying lists of portals.

Of course, the other functions within `windows.plugin.portalsinpolygon`maybe used as well.  Refer to the [API](https://github.com/hayeswise/iitc-portalsinpolygon/wiki/API) documentation or the source code for additional functions.
