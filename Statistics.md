This plugin provides numerous statistics under the /stats endpoint on your server.

All requests require an X-Plex-Token header. Where applicable, statistics are filtered by the library sections available to the user.


## TAGS:

All endpoints under stats/tag accept the following headers. All headers are optional:

"Container-Start" - Where to begin selecting records from. Defaults to 0.
"Container-Size" - How many tag records to return. Default is 25.
"Type" - Filters records by meta type. See the Meta-types section for a list of possible values.
"Section" - The library section name to filter results by.
"Include-Meta" - Whether or not to include media records for each tag type. Defaults to false.
"Meta-Size" - How many meta items to return per tag. If present, "Include-Meta" is assumed to be true. Default setting is to return all records per tag.

### Media Return values:
Returned media items contain the following values - 
    "title": title,
    "ratingKey": ratingkey,
    "added": added_at,
    "thumb": "/library/metadata/" + str(ratingkey) + "/thumb",
    "art": "/library/metadata/" + str(ratingkey) + "/art",
    "year": year,
    "section": library_section,
    "sectionId": lib_id


**/stats/tag**
Returns tag-based statistics from all possible sections

## _Actual_ tag-based statistics:
All endpoints below return their respective data, sorted by most populated.

**/stats/tag/actor**

**/stats/tag/director**

**/stats/tag/writer**

**/stats/tag/genre**

**/stats/tag/country**

**/stats/tag/mood**
Mood is like genre, but for music.

**/stats/tag/similar**
Similar items. Not sure how useful, but it's there so...

**/stats/tag/autotag**
Image tags.

**/stats/tag/collection**
Collection statistics.


## _Pseudo_ tag-based statistics:
Statistics below are not technically tag-based, but generated on available values in the metadata_items table. These values may not be 100% accurate, as not all items in the table are fully tagged.

**/stats/tag/year**

**/stats/tag/contentRating**
Most populous media, sorted by Advisory rating.

**/stats/tag/studio**

**/stats/tag/score**
Media by critic score.
