# Maps

The maps use Leaflet JS.

To embed a map you just need to put in the coordinates in the frontmatter of the page:

```yaml
layout: crag
map: [-3.2092, 53.1732, 15]
markers: 
- [-3.2048, 53.19, Parking spot]
```

The final figure of the map array is the zoom level
The label for markers is the last part too.

The `map_label_text` allows you to override the default text of the map label which is the page title.

NB. The coordinates must be in the right order. If they're the other way round you'll have a map of the ocean off the east coast of Africa.

## Future Ideas

1. I may add a zoom setting at some point. The default is currently 16 but for some maps may require a different value. Being more zoomed out would be better for mobile.
2. Add a second label option: one for parking and one for the crag or nearby crags.
3. Links to other crags inside the labels to quickly view nearby crags.


Getting coordinates:

1. Use https://espn.io/ 
2. Use https://www.openstreetmap.org.
   1. Find the location on the map. Zoom in for accuracy
   2. Right click on the point on the map and choose *Show address*. The coordinates appear in the LH sidebar. 
