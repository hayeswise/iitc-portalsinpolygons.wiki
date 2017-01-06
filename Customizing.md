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
// The keepPortalCallback function passed to getPortalsInMapBounds().
window.plugin.listhubs.isHub = function(portal) {
   var NUM_LINKS_FOR_HUB = 6;
   return (window.getPortalLinksCount(portal.options.guid) >= NUM_LINKS_FOR_HUB);
};

// Get the portals that are hubs
window.plugin.listhubs.getHubs = function () {
    var hubs; // Associative array containing IITC portals - a subset of window.portals
    hubs = window.plugin.portalsinpolygons.getPortalsInMapBounds(isHub);
    return hubs;
};

// Function to be called from the control (link) in the toolbox (or elsewhere).
window.plugin.listhubs.displayHubs = function () {
    window.plugin.portalsinpolygons.displayPortals(window.plugin.listhubs.getHubs, "List Hubs");
};

// In setup(), add a control to the toolbox.
window.plugin.listhubs.setup = function init() {
  if (window.plugin.portalsinpolygons === undefined) {
     var msg = 'IITC plugin "List Hubs" requires IITC plugin "Portals-in-Polygons".';
     console.warn(msg);
     alert(msg);
     return;
   }
   ...
   var controls = '<a id="listhubs-control" onclick="window.plugin.portalsinpolygon.displayHubs();false;" title="Display a list of hubs.">List Hubs</a>';
   jQuery("#toolbox").append(controls);
   ...
}

```

If you wanted a "List Portals (no filter)" function that behaved like the standard "Portals list" functionality from the "show list of portals" plugin, you could do something like this:

```
// Get the portals in the map without filtering any out.
window.plugin.listallportals.getUnfilteredPortals = function () {
    var hubs; // Associative array containing IITC portals - a subset of window.portals
    var isFiltered = false;
    hubs = window.plugin.portalsinpolygons.getPortalsInMapBounds(isFiltered); 
    return hubs;
};

// Function to be called from the control (link) in the toolbox (or elsewhere).
window.plugin.listallportals.displayPortalsNoFilters = function () {
    window.plugin.portalsinpolygons.displayPortals(window.plugin.portalsinpolygons.getUnfilteredPortals, "List Portals");
}

// In setup(), add a control to the toolbox.
window.plugin.listallportals.setup = function init() {
   ...
   var controls = '<a id="listallportals-ListPortals" onclick="window.plugin.portalsinpolygon.displayPortalsNoFilters();false;" title="Display a list of hubs.">List Portals</a>'
   jQuery("#toolbox").append(controls);
   ...
}
```

If you wanted to combine the "Portals in Polygons" with the `isHub()` filter for a "Hubs in Polygons" function, you could accomplish this using the same techniques as above, but use the `windows.plugin.portalsinpolygon.getContainedPortals()` function to get the portals.

# Using Non-display Functions
The functions `getPortalsInMapBounds` and `getContainedPortals` may be useful for applications other than displaying lists of portals.  For example, the `window.plugin.listhubs.getHubs` function shown above might be useful in another application.

Of course, the other functions within `windows.plugin.portalsinpolygon`maybe used as well.  Refer to the [API](https://github.com/hayeswise/iitc-portalsinpolygon/wiki/API) documentation or the source code for additional functions.
