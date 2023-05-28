# Maps

The maps use Leaflet JS.

To embed a map you just need to make sure the page layout is crag and put in the coordinates in the frontmatter of the page:

```yaml
layout: crag
longlat: [-3.2092, 53.1732]
map_label_text: Parking
```
The `map_label_text` allows you to override the default text of the map label which is the page title.

NB. The coordinated must be in the right order. If they're the other way round you'll have a map of the ocean off the east coast of Africa.

## Future Ideas

1. I may add a zoom setting at some point. The default is currently 16 but for some maps may require a different value. Being more zoomed out would be better for mobile.
2. Add a second lable option: one for parking and one for the crag or nearby crags.


Getting coordinates:

1. Use https://espn.io/ 
2. Use https://www.openstreetmap.org.
   1. Find the location on the map. Zoom in for accuracy
   2. Right click on the point on the map and choose *Center Map here* 
   3. In the search box top right click on *where is this*. The coordinates appear so copy and paste them and switch them round, low number (longitude) first.