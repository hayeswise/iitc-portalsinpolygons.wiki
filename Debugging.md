If you are trying to debug issues in Portals-in-Polygons, thank you!

# Desktop Web Browser
## TypeError: L is not a constructor
If you have the browser console window open, the first time you click on one of the toolbox controls, you'll likely get a `TypeError: L is not a constructor' exception.  Click the resume execution button.  This is a well known error in IITC, apparently due to a symbol/name conflict between the stock Ingress Intel map and the Leaflet module used by IITC.

## Logs
Currently, Portals-in-Polygons writes out much of the data it processes out to the console.  As such, this may be helpful in debugging issues.