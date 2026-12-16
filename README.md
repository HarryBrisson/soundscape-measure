# soundscape-measure

**Where Chicago's music happened.** A byop/v1 measure source for Penlight (ward-wise-civic-tech). The
places come from [Soundscape](https://soundscape.wardwise.org), a map of the places tied to Chicago's
musicians where you can hear their songs as you go. Every tie on the map shows its source.

This repo holds the published layer only. The site and its pipeline live elsewhere.

## Results (built 2026-12-16)

- **465 artists, 2,829 ties to places.** Chicago's 100 most played artists on YouTube, the top 25 in each of eight
  genres (rap, R&B, rock, jazz, blues, gospel, house, Latin), and the five most played from each community area.
- **Most music places per km²:** the Loop (65.7), Grand Boulevard (28.0), Near North Side (27.4), Near South Side (24.0),
  Douglas (19.1). The median community area has 2.3.
- **Fewest:** O'Hare (0.27), Hegewisch (0.33), South Deering (0.44), Portage Park (0.74). Every community
  area and ward has music places.

## Metrics

| metric | meaning | highest community areas | areas at zero |
|---|---|---|---|
| `music_place_ties_per_sqkm` | every tie between a musician and a place | Loop, Grand Boulevard, Near North Side | 0 |
| `music_heritage_weighted_per_sqkm` | every tie, weighted by plays | Loop, Grand Boulevard, Near North Side | 0 |
| `music_roots_weighted_per_sqkm` | born, grew up or lived there, weighted by plays | Douglas, Kenwood, Grand Boulevard | 1 |
| `music_schools_per_sqkm` | studied there, from grade school to college | Loop, Douglas, Grand Boulevard | 27 |
| `music_stages_per_sqkm` | played there | Loop, Lake View, Near North Side | 9 |
| `music_studios_per_sqkm` | recorded, ran a label or worked there | Near South Side, Near North Side, Loop | 23 |
| `music_sung_about_per_sqkm` | named in a song | Oakland, Grand Boulevard, Near North Side | 0 |
| `music_remembered_per_sqkm` | murals, memorials and graves | Grand Boulevard, Greater Grand Crossing, Douglas | 27 |
| `music_rap_per_sqkm` | every tie of rap and drill artists | Loop, Near North Side, Near South Side | 2 |
| `music_rnb_per_sqkm` | every tie of R&B and soul artists | Loop, Douglas, Oakland | 13 |
| `music_rock_per_sqkm` | every tie of rock and punk artists | Loop, Lake View, West Town | 15 |
| `music_jazz_per_sqkm` | every tie of jazz artists | Loop, Grand Boulevard, Hyde Park | 26 |
| `music_blues_per_sqkm` | every tie of blues artists | Grand Boulevard, Loop, Near South Side | 32 |
| `music_everyone_per_sqkm` | every tie of all 520 artists researched | Loop, Near North Side, Grand Boulevard | 0 |
| `music_since_2000_per_sqkm` | born, lived, studied, played, recorded or sang about, 2000 or later | Loop, Near North Side, Lake View | 0 |
| `music_before_2000_per_sqkm` | the same, before 2000 | Loop, Grand Boulevard, Near South Side | 7 |

All are `sum` metrics per km², higher is better, in the culture category with `default_weight` 0.
"Weighted by plays" multiplies each tie by log10(1 + the artist's YouTube plays). An artist tied to a
place twice in the same way counts once.

**Who counts.** Only the 465 artists on those lists count, except in `music_everyone_per_sqkm`. YouTube plays undercount early
musicians, so some important ones (Otis Rush, King Oliver, Thomas A. Dorsey) count only there.

**Before and since 2000.** A tie that spans 2000 counts in both. Dates come from the source; where it gives none, the artist's
birth, death or founding year is used if it settles the question. About three in ten of the ties that could count have no usable date
and are in neither score. Songs count by release year, which can be a reissue's. Recent years have more ties partly because more
is written online about them.

**Sung about comes from lyrics.** We read the lyrics of 16,896 songs by these artists for Chicago places.
A model confirmed each hit, and wrong matches found by hand were removed. The metric rests on 466 ties.
Many of the artists' songs have no public lyrics, so some places are missed. Rappers name far more
places than other musicians, so the scores lean toward them.

**Genres.** A model gave each artist one main genre from Spotify's tags and what is known about them, and clear errors
were fixed by hand. Some little-known artists' genres are a best guess. Five genres are scored by area; the others rest on too few
artists or areas. More than half of the rap ties (382 of 682) are places named in lyrics.

## How it works

1. **Artists.** Wikidata people and groups tied to Chicago (born, lived, formed, worked or died there), ranked by YouTube plays
   of videos on their own channels. Web searches by genre and by community area add artists that Wikidata or Wikipedia readership
   misses. The five from each community area were born, grew up or lived there (Burnside has three).
2. **Places.** For each artist, a Perplexity web search lists places with a source and a quote. A second
   model checks each one against search results and drops what it can't support or what lies outside the
   city. Fan wikis and forums are allowed; the site labels every source by type.
   A last check reads each artist's whole record for anything that belongs to someone else with the same name.
3. **Locations.** Addresses go through the City of Chicago street centerlines (Ward Wise's geocoder),
   intersections through the centerlines' cross streets, and the rest by name through Nominatim. Wrong matches found by hand
   are corrected or dropped.
4. **Points.** Each tie is one point. A place gives it to the area it is in. A street is a point every
   50 m sharing the tie, so an area gets its share by length. A tie to a whole neighborhood, including one named in a song, and a tie to
   an artist's current home, is shared over a 250 m grid across the community area, so no home's location
   is published.

## Files

- `layers/aggregation_spec.json`: the spec.
- `layers/music_ties.geojson`: 52,904 points with `ties`, `prestige`, the same split by kind
  (`ties_roots`, `ties_school`, `ties_stage`, `ties_studio`, `ties_memorial`, `ties_song`, `ties_other`,
  `prestige_roots`), by genre (`genre_rap`, `genre_rnb`, `genre_rock`, `genre_jazz`, `genre_blues`), `ties_all`, `era_since`, `era_before` and `from` (place, street, community_area).

    byop validate layers
