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

<a name="wrapper"></a>

## wrapper(plugin_info)
Closure function for Portals-in-Polygon.

Standard IITC wrapper pattern used to create the plugin's closure when 
"installed" using `document.createElement("script".appendChild(document.createTextNode('('+ wrapper +')('+JSON.stringify(info)+');'));`

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| plugin_info | <code>Object</code> | Greasemonkey/Tampermonkey information about the plugin. |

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
