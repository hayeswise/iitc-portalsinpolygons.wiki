## Functions

<dl>
<dt><a href="#wrapper">wrapper()</a></dt>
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
</dl>

<a name="wrapper"></a>

## wrapper()
Closure function for Portals-in-Polygon.

Standard IITC wrapper pattern used to create the plugin's closure when 
"installed" using `document.createElement("script".appendChild(document.createTextNode('('+ wrapper +')('+JSON.stringify(info)+');'));`

**Kind**: global function  
<a name="external_window.portals"></a>

## window.portals
The IITC portals object (used as a map) that contains a list of the cached 
portal information for the portals in the current and surrounding view.

**Kind**: global external  
**See**: [Ingress Intel Total Conversion](https://iitc.me/)  
