It's been one week of Sprint 1.

**Alex**: (todo get screenshots)
- Center on Stanford campus
- On the emulator, geolocation does not work.
- Added the search bar on the top
- Suggestion: Change the icon for authors and the map.
- Suggestion: Perhaps click a button to go to your current 
- Next steps: link the search to actual functionality, 
  - Suggestion: If you're in Stanford or within a 2-mile radius of Stanford, center on your location. If not in Stanford, don't show your location.

**Shana**: ([slides](https://docs.google.com/presentation/d/1_bln_Hi_w3ws5YNhpxWeuKkiyv2i0I_Ny8YK9VRNfpA/edit?usp=sharing_eil&ts=5c48472e))
- Centered at Stanford
- Added a marker at the Stanford Daily building, with title and description
- Can use multiple markers from Stanford Daily API
- Next steps:
  - Each marker represents a location, and it shows a list of multiple articles which should be linked.
  - Maybe use `showsPointsOfInterest` to de-clutter the map.

**Yifei**: (todo get doc)
- List of notable places
- People often used different tags for the same thing.
- Set up the REST API endpoints: with name, description, coordinates, article count
  - one endpoint for location list, one endpoint location detail: with articles for detail.
- Some places have a lot of articles, some have less
- Full text search?
- Todo: Add more places, locations, code into JSON

# Sprint planning
Sprint 1 will last 3 weeks, instead of 2 weeks. This way, we'll have an extra week to implement the "nearest to me" and "search" features.