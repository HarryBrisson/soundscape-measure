# soundscape-measure

**Where Chicago's music happened.** A byop/v1 measure source for Penlight (ward-wise-civic-tech). The
places come from [Soundscape](https://soundscape.wardwise.org), a map of the places tied to Chicago's
musicians where you can hear their songs as you go. Every tie on the map shows its source.

This repo holds the published layer only. The site and its pipeline live elsewhere.

## Results (built 2026-12-14)

- **402 artists, 2,269 ties to places.** The 100 most played on YouTube, plus at least five artists
  found for each community area, many of them local and little known.
- **Most music places per km²:** the Loop (54.7), Near North Side (22.8), Near South Side (17.9),
  Lake View (17.1), Grand Boulevard (16.7). The median community area has 2.2.
- **Fewest:** O'Hare (0.26), South Deering (0.27), Hegewisch (0.32), Riverdale (0.56). Every community
  area and ward has music places.

## Metrics

| metric | meaning | highest community areas | areas at zero |
|---|---|---|---|
| `music_place_ties_per_sqkm` | every tie between a musician and a place | Loop, Near North Side, Near South Side | 0 |
| `music_heritage_weighted_per_sqkm` | every tie, weighted by plays | Loop, Near North Side, Grand Boulevard | 0 |
| `music_roots_weighted_per_sqkm` | born, grew up, lived or studied there, weighted by plays | Loop, Douglas, Kenwood | 2 |
| `music_stages_per_sqkm` | played there | Loop, Lake View, Near North Side | 8 |
| `music_studios_per_sqkm` | recorded, ran a label or worked there | Near South Side, Loop, Near North Side | 24 |
| `music_sung_about_per_sqkm` | named in a song | Kenwood, Oakland, Douglas | 25 |
| `music_remembered_per_sqkm` | murals, memorials and graves | Grand Boulevard, Greater Grand Crossing, Douglas | 30 |

All are `sum` metrics per km², higher is better, in the culture category with `default_weight` 0.
"Weighted by plays" multiplies each tie by log10(1 + the artist's YouTube plays). An artist tied to a
place twice in the same way counts once.

Two limits to know about:

- **Roots includes colleges.** "Studied" covers Columbia College, Roosevelt and UIC as well as high
  schools, which lifts the Loop and Near West Side.
- **Sung about is thin.** It rests on 50 ties, found only where research on an artist mentioned the song.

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
- `layers/music_ties.geojson`: 21,660 points with `ties`, `prestige`, the same split by kind
  (`ties_roots`, `ties_stage`, `ties_studio`, `ties_memorial`, `ties_song`, `ties_other`,
  `prestige_roots`) and `from` (place, street, community_area).

    byop validate layers
