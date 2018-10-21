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
```
    "title": title,
    "ratingKey": ratingkey,
    "added": added_at,
    "thumb": "/library/metadata/" + str(ratingkey) + "/thumb",
    "art": "/library/metadata/" + str(ratingkey) + "/art",
    "year": year,
    "section": library_section,
    "sectionId": lib_id
```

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


## Users:

**/stats/user** - Returns media view statistics for all users. Note, you should probably filter this by the current user's user ID if they're not a "master user"

### Accepts the following headers:

"Type" - Filter by media type. Accepts "movie/episode/track".

"Userid" - Filter by user ID.

"Username" - Filter by user name.

"Container-start" - Which record number to start with.

"Container-Size" - How many records (per user) to return.

"Device" - Filter results by device ID? 

"Title" - Not sure what the thought was here, I don't think it's currently implemented...


## Library

**/stats/library**
Return format:
```
<MediaContainer size="4" version="1.1.105">
    <Section title="Movies" mediaSize="10184502996959" totalItems="1546" playCount="823" playableItems="1544" type="movie" id="1" watchedItems="488">
        <Movie totalItems="1544">
            <lastViewed grandparentTitle="" username="some_user" lastViewedAt="1540135514" art="/library/metadata/12511/art" thumb="/library/metadata/12511/thumb" title="The Meg" userId="18995643" ratingKey="12511"/>
        </Movie>
        <Collection totalItems="2"/>
    </Section>
    <Section title="TV Shows" mediaSize="2013252655685" totalItems="1959" playCount="1110" playableItems="1694" type="show" id="2" watchedItems="675">
        <Show totalItems="85"/>
        <Season totalItems="180"/>
        <Episode totalItems="1694">
            <lastViewed grandparentTitle="Doctor Who (2005)" username="digitalhigh" lastViewedAt="1540157190" art="/library/metadata/12976/art" thumb="/library/metadata/12976/thumb" title="Rosa" userId="1" ratingKey="12976"/>
        </Episode>
    </Section>
    <Section title="Music" mediaSize="11060101134" totalItems="1123" playCount="123" playableItems="1026" type="music" id="3" watchedItems="95">
        <Artist totalItems="11"/>
        <Album totalItems="86"/>
        <Track totalItems="1026">
            <lastViewed grandparentTitle="Nine Inch Nails" username="digitalhigh" lastViewedAt="1539971946" art="/library/metadata/2209/art" thumb="/library/metadata/2209/thumb" title="10 Miles High" userId="1" ratingKey="2209"/>
        </Track>
    </Section>
    <Section title="Photos" mediaSize="732140" totalItems="4" playCount="0" playableItems="0" type="photo" id="4">
        <Photo totalItems="4"/>
    </Section>
</MediaContainer>
```


