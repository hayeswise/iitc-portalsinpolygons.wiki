## Modules

<dl>
<dt><a href="#module_portalsinpolygon">portalsinpolygon</a> : <code>function</code></dt>
<dd><p>Portals-in-Polygon IITC plugin.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#wrapper">wrapper(plugin_info)</a></dt>
<dd><p>Closure function for Portals-in-Polygon.</p>
<p>Standard IITC wrapper pattern used to create the plugin&#39;s closure when
&quot;installed&quot; using <code>document.createElement(&quot;script&quot;.appendChild(document.createTextNode(&#39;(&#39;+ wrapper +&#39;)(&#39;+JSON.stringify(info)+&#39;);&#39;));</code></p>
</dd>
</dl>

## External

<dl>
<dt><a href="#external_window.map">window.map</a></dt>
<dd><p>The IITC map object (a Leaflet map).</p>
</dd>
<dt><a href="#external_window.portals">window.portals</a></dt>
<dd><p>The IITC portals object (used as a map) that contains a list of the cached
portal information for the portals in the current and surrounding view.</p>
</dd>
<dt><a href="#external_window.plugin.portalslist">window.plugin.portalslist</a></dt>
<dd><p>The &quot;show list of portals&quot; plugin object, properties, and methods.</p>
</dd>
<dt><a href="#external_L.LatLng">L.LatLng</a></dt>
<dd><p>The Leaflet LatLng class.</p>
</dd>
<dt><a href="#external_L.Polyline">L.Polyline</a></dt>
<dd><p>The Leaflet Polyline class.</p>
</dd>
<dt><a href="#external_L.Polygon">L.Polygon</a></dt>
<dd><p>The Leaflet Polygon class.
L.GeodesicPolygon and L.GeodesicCircle extend L.Polygon.</p>
</dd>
</dl>

<a name="module_portalsinpolygon"></a>

## portalsinpolygon : <code>function</code>
Portals-in-Polygon IITC plugin.


* [portalsinpolygon](#module_portalsinpolygon) : <code>function</code>
    * [~keepPortalCallback](#module_portalsinpolygon..keepPortalCallback) : <code>function</code>
    * [~keepPortalCallback](#module_portalsinpolygon..keepPortalCallback) : <code>function</code>

<a name="module_portalsinpolygon..keepPortalCallback"></a>

### portalsinpolygon~keepPortalCallback : <code>function</code>
This callback type is called `requestCallback` and is displayed as a global symbol.

**Kind**: inner typedef of <code>[portalsinpolygon](#module_portalsinpolygon)</code>  

| Param | Type | Description |
| --- | --- | --- |
| portals | <code>Object</code> | An associative array of IITC portal objects. |

<a name="module_portalsinpolygon..keepPortalCallback"></a>

### portalsinpolygon~keepPortalCallback : <code>function</code>
Returns true if the the provided portal passes the test implemented by the callback function.  Used to determine
if the portal should be displayed in the list of portals.

**Kind**: inner typedef of <code>[portalsinpolygon](#module_portalsinpolygon)</code>  

| Param | Type | Description |
| --- | --- | --- |
| portal | <code>Object</code> | An IITC portal object. |

<a name="wrapper"></a>

## wrapper(plugin_info)
Closure function for Portals-in-Polygon.

Standard IITC wrapper pattern used to create the plugin's closure when
"installed" using `document.createElement("script".appendChild(document.createTextNode('('+ wrapper +')('+JSON.stringify(info)+');'));`

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| plugin_info | <code>Object</code> | Greasemonkey/Tampermonkey information about the plugin. |


* [wrapper(plugin_info)](#wrapper)
    * [~self](#wrapper..self) : <code>object</code>
        * [.getContainedPortals([keepPortalFn])](#wrapper..self.getContainedPortals) ⇒ <code>Object</code>
        * [.getLayerClassName(layer)](#wrapper..self.getLayerClassName) ⇒ <code>String</code>
        * [.getPortalGuidsFilteredByLayerGroup(portals)](#wrapper..self.getPortalGuidsFilteredByLayerGroup) ⇒ <code>Array.&lt;string&gt;</code>
        * [.getPortalsInMapBounds([keepPortalFn])](#wrapper..self.getPortalsInMapBounds) ⇒ <code>Object</code>
        * [.getToolboxControls()](#wrapper..self.getToolboxControls) ⇒ <code>Object</code>
        * [.isPortalDisplayed(portal)](#wrapper..self.isPortalDisplayed) ⇒ <code>Object</code> &#124; <code>null</code>
        * [.listContainedPortals()](#wrapper..self.listContainedPortals)
        * [.prerequisitePluginsInstalled()](#wrapper..self.prerequisitePluginsInstalled) ⇒ <code>true</code> &#124; <code>false</code>
        * [.setup()](#wrapper..self.setup)
    * [~test()](#wrapper..test)

<a name="wrapper..self"></a>

### wrapper~self : <code>object</code>
Base context for plugin (required).

**Kind**: inner namespace of <code>[wrapper](#wrapper)</code>  

* [~self](#wrapper..self) : <code>object</code>
    * [.getContainedPortals([keepPortalFn])](#wrapper..self.getContainedPortals) ⇒ <code>Object</code>
    * [.getLayerClassName(layer)](#wrapper..self.getLayerClassName) ⇒ <code>String</code>
    * [.getPortalGuidsFilteredByLayerGroup(portals)](#wrapper..self.getPortalGuidsFilteredByLayerGroup) ⇒ <code>Array.&lt;string&gt;</code>
    * [.getPortalsInMapBounds([keepPortalFn])](#wrapper..self.getPortalsInMapBounds) ⇒ <code>Object</code>
    * [.getToolboxControls()](#wrapper..self.getToolboxControls) ⇒ <code>Object</code>
    * [.isPortalDisplayed(portal)](#wrapper..self.isPortalDisplayed) ⇒ <code>Object</code> &#124; <code>null</code>
    * [.listContainedPortals()](#wrapper..self.listContainedPortals)
    * [.prerequisitePluginsInstalled()](#wrapper..self.prerequisitePluginsInstalled) ⇒ <code>true</code> &#124; <code>false</code>
    * [.setup()](#wrapper..self.setup)

<a name="wrapper..self.getContainedPortals"></a>

#### self.getContainedPortals([keepPortalFn]) ⇒ <code>Object</code>
Returns an array of IITC portals contained in the polygons and circles
drawn on the map.<br>
Checks for layers of type L.Polygon, which includes L.GeodesicPolygon
and L.GeodesicCircle, and L.Polyline, which in L.GeodesicPolyline.

**Kind**: static method of <code>[self](#wrapper..self)</code>  
**Returns**: <code>Object</code> - A collection of IITC portals.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [keepPortalFn] | <code>keepPortalCallback</code> &#124; <code>true</code> &#124; <code>false</code> | <code>window.plugin.portalsinpolygon.isPortalDisplayed</code> | If a  callback function is  provided, it will be called and passed the IITC portal object. If keepPortalFn is not a function and is set to  something falsy, the portals will not be filtered.  If keepPortalCallback is not provided, explicitly 	undefined, or something truthy, then the default filtering will be  performed which is to filter portals based on the layer group selections of "Unclaimed Portals", 	"Level 1 Portals" to "Level 8 Portals", "Enlightened" and "Resistance". |

<a name="wrapper..self.getLayerClassName"></a>

#### self.getLayerClassName(layer) ⇒ <code>String</code>
Returns a string representation of the layer class (e.g., "L.GeodesicPolygon" and "L.Marker").

**Kind**: static method of <code>[self](#wrapper..self)</code>  
**Returns**: <code>String</code> - A string representation of the layer class.  

| Param | Type | Description |
| --- | --- | --- |
| layer | <code>L.Layer</code> | An object whose class extends L.Layer. |

<a name="wrapper..self.getPortalGuidsFilteredByLayerGroup"></a>

#### self.getPortalGuidsFilteredByLayerGroup(portals) ⇒ <code>Array.&lt;string&gt;</code>
Returns a set of guids belonging to the portals filtered by the layer group selections of
"Unclaimed Portals", "Level 1 Portals" to "Level 8 Portals", "Enlightened" and "Resistance".

**Kind**: static method of <code>[self](#wrapper..self)</code>  
**Returns**: <code>Array.&lt;string&gt;</code> - An array of portal guids.  

| Param | Type | Description |
| --- | --- | --- |
| portals | <code>Object</code> | An associative array of IITC portal objects. |

<a name="wrapper..self.getPortalsInMapBounds"></a>

#### self.getPortalsInMapBounds([keepPortalFn]) ⇒ <code>Object</code>
Returns the portals within the displayed map boundaries.

**Kind**: static method of <code>[self](#wrapper..self)</code>  
**Returns**: <code>Object</code> - An associative array of IITC portal objects (a subset of `window.portals`).  
**Todo**

- [ ] refactor this to accept an optional filter function {(function|true|false)}


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [keepPortalFn] | <code>keepPortalCallback</code> &#124; <code>true</code> &#124; <code>false</code> | <code>self.isPortalDisplayed</code> | If a callback function is  provided, it will be called and passed the IITC portal object. If keepPortalFn is not a function and is set to  something falsy, the portals will not be filtered.  If keepPortalCallback is not provided, explicitly 	undefined, or something truthy, then the default filtering will be  performed which is to filter portals based on the layer group selections of "Unclaimed Portals", 	"Level 1 Portals" to "Level 8 Portals", "Enlightened" and "Resistance". |

<a name="wrapper..self.getToolboxControls"></a>

#### self.getToolboxControls() ⇒ <code>Object</code>
Returns the DOM elements containing the plugin controls to be appended to the IITC toolbox.
<br>
Intentioinally public to allow friendly plugins the ability to group and hide controls.

**Kind**: static method of <code>[self](#wrapper..self)</code>  
**Returns**: <code>Object</code> - DOM elements.  
<a name="wrapper..self.isPortalDisplayed"></a>

#### self.isPortalDisplayed(portal) ⇒ <code>Object</code> &#124; <code>null</code>
Returns the portal if it is displayed based on the the layer group selections of "Unclaimed Portals",
"Level 1 Portals" to "Level 8 Portals", "Enlightened" and "Resistance".  Returns null if it is not
displayed.

**Kind**: static method of <code>[self](#wrapper..self)</code>  
**Returns**: <code>Object</code> &#124; <code>null</code> - The IITC portal object or null.  

| Param | Type | Description |
| --- | --- | --- |
| portal | <code>Object</code> | An IITC portal object. |

<a name="wrapper..self.listContainedPortals"></a>

#### self.listContainedPortals()
Lists out portals in polygons and circles.

**Kind**: static method of <code>[self](#wrapper..self)</code>  
<a name="wrapper..self.prerequisitePluginsInstalled"></a>

#### self.prerequisitePluginsInstalled() ⇒ <code>true</code> &#124; <code>false</code>
Checks if the pre-requisite plugins are installed.  If not, displays an alert.

**Kind**: static method of <code>[self](#wrapper..self)</code>  
<a name="wrapper..self.setup"></a>

#### self.setup()
Setup function called by IITC.

**Kind**: static method of <code>[self](#wrapper..self)</code>  
<a name="wrapper..test"></a>

### wrapper~test()
JSDoc test function.

**Kind**: inner method of <code>[wrapper](#wrapper)</code>  
<a name="external_window.map"></a>

## window.map
The IITC map object (a Leaflet map).

**Kind**: global external  
**See**: [Ingress Intel Total Conversion](https://iitc.me/)  
<a name="external_window.portals"></a>

## window.portals
The IITC portals object (used as a map) that contains a list of the cached
portal information for the portals in the current and surrounding view.

**Kind**: global external  
**See**: [Ingress Intel Total Conversion](https://iitc.me/)  
<a name="external_window.plugin.portalslist"></a>

## window.plugin.portalslist
The "show list of portals" plugin object, properties, and methods.

**Kind**: global external  
**See**: ["show list of portals"](http://leafletjs.com/) plugin source code for further information.  
<a name="external_L.LatLng"></a>

## L.LatLng
The Leaflet LatLng class.

**Kind**: global external  
**See**: [Leaflet](http://leafletjs.com/) documentation for further information.  
<a name="external_L.Polyline"></a>

## L.Polyline
The Leaflet Polyline class.

**Kind**: global external  
**See**: [Leaflet](http://leafletjs.com/) documentation for further information.  
<a name="external_L.Polygon"></a>

## L.Polygon
The Leaflet Polygon class.
L.GeodesicPolygon and L.GeodesicCircle extend L.Polygon.

**Kind**: global external  
**See**: [Leaflet](http://leafletjs.com/) documentation for further information.  
