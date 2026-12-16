# soundscape-measure

**Where Chicago's music happened.** A byop/v1 measure source for Penlight (ward-wise-civic-tech). The
places come from [Soundscape](https://soundscape.wardwise.org), a map of the places tied to Chicago's
musicians where you can hear their songs as you go. Every tie on the map shows its source.

This repo holds the published layer only. The site and its pipeline live elsewhere.

## Results (built 2026-12-15)

- **402 artists, 2,682 ties to places.** The 100 most played on YouTube, plus at least five artists
  found for each community area, many of them local and little known.
- **Most music places per km²:** the Loop (57.7), Near North Side (26.7), Near South Side (20.2),
  Grand Boulevard (19.9), Lake View (18.4). The median community area has 2.5.
- **Fewest:** O'Hare (0.29), Hegewisch (0.33), South Deering (0.41), Dunning (0.81). Every community
  area and ward has music places.

## Metrics

| metric | meaning | highest community areas | areas at zero |
|---|---|---|---|
| `music_place_ties_per_sqkm` | every tie between a musician and a place | Loop, Near North Side, Near South Side | 0 |
| `music_heritage_weighted_per_sqkm` | every tie, weighted by plays | Loop, Near North Side, Grand Boulevard | 0 |
| `music_roots_weighted_per_sqkm` | born, grew up or lived there, weighted by plays | Oakland, Douglas, Kenwood | 2 |
| `music_schools_per_sqkm` | studied there, from grade school to college | Loop, Douglas, Lincoln Park | 24 |
| `music_stages_per_sqkm` | played there | Loop, Lake View, Near North Side | 8 |
| `music_studios_per_sqkm` | recorded, ran a label or worked there | Near South Side, Loop, Near North Side | 24 |
| `music_sung_about_per_sqkm` | named in a song | Near North Side, Oakland, Grand Boulevard | 0 |
| `music_remembered_per_sqkm` | murals, memorials and graves | Grand Boulevard, Greater Grand Crossing, Douglas | 26 |
| `music_rap_per_sqkm` | every tie of rap and drill artists | Loop, Near North Side, Hyde Park | 3 |
| `music_rnb_per_sqkm` | every tie of R&B and soul artists | Oakland, Douglas, Loop | 12 |
| `music_rock_per_sqkm` | every tie of rock and punk artists | Loop, Lake View, West Town | 14 |
| `music_jazz_per_sqkm` | every tie of jazz artists | Loop, Douglas, Hyde Park | 24 |
| `music_blues_per_sqkm` | every tie of blues artists | Grand Boulevard, Loop, Near South Side | 32 |

All are `sum` metrics per km², higher is better, in the culture category with `default_weight` 0.
"Weighted by plays" multiplies each tie by log10(1 + the artist's YouTube plays). An artist tied to a
place twice in the same way counts once.

**Sung about comes from lyrics.** We read the lyrics of 13,852 songs by these artists for Chicago places.
A model confirmed each hit, and wrong matches found by hand were removed. The metric rests on 440 ties.
About 40% of the artists' songs had no public lyrics, so some places are missed. Rappers name far more
places than other musicians, so the scores lean toward them.

**Genres.** A model gave each artist one main genre from Spotify's tags and what is known about them, and clear errors
were fixed by hand. Some little-known artists' genres are a best guess. Only the five genres with at least three artists in
19 or more community areas are scored; house, gospel, Latin, classical and pop have too few, and folk leans on three artists.
More than half of the rap ties (352 of 647) are places named in lyrics.

## How it works

1. **Artists.** Wikidata people and groups tied to Chicago (born, lived, formed, worked or died there).
   The 300 most-read on English Wikipedia in 2025 are ranked by YouTube plays of videos on their own
   channels, and the top 100 kept. A web search per community area then adds artists until each area has
   at least five (Burnside has three).
2. **Places.** For each artist, a Perplexity web search lists places with a source and a quote. A second
   model checks each one against search results and drops what it can't support or what lies outside the
   city. Fan wikis and forums are allowed; the site labels every source by type.
   A last check reads each artist's whole record for anything that belongs to someone else with the same name. It
   removed 11 ties and cut the plays credited to 48 artists. The top 100 was picked before this check: two of them
   (Do or Die and Dolla) fall below the cut on the corrected plays and were kept.
3. **Locations.** Addresses go through the City of Chicago street centerlines (Ward Wise's geocoder),
   intersections through the centerlines' cross streets, and the rest by name through Nominatim.
4. **Points.** Each tie is one point. A place gives it to the area it is in. A street is a point every
   50 m sharing the tie, so an area gets its share by length. A tie to a whole neighborhood, including one named in a song, and a tie to
   an artist's current home, is shared over a 250 m grid across the community area, so no home's location
   is published.

## Files

- `layers/aggregation_spec.json`: the spec.
- `layers/music_ties.geojson`: 47,969 points with `ties`, `prestige`, the same split by kind
  (`ties_roots`, `ties_school`, `ties_stage`, `ties_studio`, `ties_memorial`, `ties_song`, `ties_other`,
  `prestige_roots`), by genre (`genre_rap`, `genre_rnb`, `genre_rock`, `genre_jazz`, `genre_blues`) and `from` (place, street, community_area).

    byop validate layers
