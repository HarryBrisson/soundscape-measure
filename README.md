# soundscape-measure

**Where Chicago's music happened.** A byop/v1 measure source for Penlight (ward-wise-civic-tech). The
places come from [Soundscape](https://soundscape.wardwise.org), a map of the places tied to Chicago's
musicians where you can hear their songs as you go. Every tie on the map shows its source.

This repo holds the published layer only. The site and its pipeline live elsewhere.

## Results (built 2026-12-14)

- **402 artists, 2,310 ties to places.** The 100 most played on YouTube, plus at least five artists
  found for each community area, many of them local and little known.
- **Most music places per km²:** the Loop (55.5), Near North Side (23.6), Near South Side (18.6),
  Lake View (17.3), Grand Boulevard (16.8). The median community area has 2.3.
- **Fewest:** Hegewisch and O'Hare (0.27), South Deering (0.29), Riverdale (0.58). Every community area
  and ward has a value.

## Metrics

| metric | meaning | better |
|---|---|---|
| `music_place_ties_per_sqkm` | ties between Chicago musicians and places (born, lived, played, recorded, remembered) per km² | higher |
| `music_heritage_weighted_per_sqkm` | the same, each tie weighted by log10(1 + the artist's YouTube plays) | higher |

Both are `sum` metrics in the culture category with `default_weight` 0.

## How it works

1. **Artists.** Wikidata people and groups tied to Chicago (born, lived, formed, worked or died there).
   The 300 most-read on English Wikipedia in 2025 are ranked by YouTube plays of videos on their own
   channels, and the top 100 kept. A web search per community area then adds artists until each area has
   at least five (Burnside has three).
2. **Places.** For each artist, a Perplexity web search lists places with a source and a quote. A second
   model checks each one against search results and drops what it can't support or what lies outside the
   city. Fan wikis and forums are allowed; the site labels every source by type.
3. **Locations.** Addresses go through the City of Chicago street centerlines (Ward Wise's geocoder),
   intersections through the centerlines' cross streets, and the rest by name through Nominatim.
4. **Points.** Each tie is one point. A place gives it to the area it is in. A street is a point every
   50 m sharing the tie, so an area gets its share by length. A tie to a whole neighborhood, and a tie to
   an artist's current home, is shared over a 250 m grid across the community area, so no home's location
   is published.

## Files

- `layers/aggregation_spec.json`: the spec.
- `layers/music_ties.geojson`: 26,537 points with `ties`, `prestige` and `from` (place, street,
  community_area).

    byop validate layers
