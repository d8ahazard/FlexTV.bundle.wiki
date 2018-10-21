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


### Tag Return format (XML):
Returned media items contain the following values - 
```
    This XML file does not appear to have any style information associated with it. The document tree is shown below.

<MediaContainer size="12" version="1.1.105">
	<Mood size="2">
		<Tag totalItems="147" trackCount="147" title="Defiant">
			<Meta type="track" size="2">
				<Media grandparentTitle="Eminem" added="2017-05-03 10:39:04" art="/library/metadata/2662/art" thumb="/library/metadata/2662/thumb" title="Stan" parentTitle="Curtain Call: The Hits" section="Music" sectionId="3" ratingKey="2662" year="2005" size="0"/>
				<Media grandparentTitle="Eminem" added="2017-05-03 10:39:03" art="/library/metadata/2624/art" thumb="/library/metadata/2624/thumb" title="Rain man" parentTitle="Encore" section="Music" sectionId="3" ratingKey="2624" size="0"/>
			</Meta>
		</Tag>
		<Tag totalItems="102" trackCount="102" title="Wary">
			<Meta type="track" size="2">
				<Media grandparentTitle="Eminem" added="2017-05-03 10:39:04" art="/library/metadata/2662/art" thumb="/library/metadata/2662/thumb" title="Stan" parentTitle="Curtain Call: The Hits" section="Music" sectionId="3" ratingKey="2662" year="2005" size="0"/>
				<Media grandparentTitle="Eminem" added="2017-05-03 10:39:03" art="/library/metadata/2624/art" thumb="/library/metadata/2624/thumb" title="Rain man" parentTitle="Encore" section="Music" sectionId="3" ratingKey="2624" size="0"/>
			</Meta>
		</Tag>
	</Mood>
	<Country size="2">
		<Tag totalItems="1141" movieCount="1141" title="USA">
			<Meta type="movie" size="2">
				<Media added="2018-10-19 13:27:41" art="/library/metadata/12972/art" thumb="/library/metadata/12972/thumb" title="Gremlins 2: The New Batch" section="Movies" sectionId="1" ratingKey="12972" year="1990" size="0"/>
				<Media added="2018-10-11 01:40:00" art="/library/metadata/12928/art" thumb="/library/metadata/12928/thumb" title="Searching" section="Movies" sectionId="1" ratingKey="12928" year="2018" size="0"/>
			</Meta>
		</Tag>
		<Tag totalItems="145" movieCount="144" artistCount="1" title="United Kingdom">
			<Meta type="movie" size="2">
				<Media added="2018-10-16 10:41:05" art="/library/metadata/12957/art" thumb="/library/metadata/12957/thumb" title="Whitney" section="Movies" sectionId="1" ratingKey="12957" year="2018" size="0"/>
				<Media added="2018-10-09 10:16:01" art="/library/metadata/12913/art" thumb="/library/metadata/12913/thumb" title="A Prayer Before Dawn" section="Movies" sectionId="1" ratingKey="12913" year="2018" size="0"/>
			</Meta>
			<Meta type="artist" size="1">
				<Media added="2012-11-12 02:19:08" art="/library/metadata/1727/art" thumb="/library/metadata/1727/thumb" title="The Beatles" section="Music" sectionId="3" ratingKey="1727" size="0"/>
			</Meta>
		</Tag>
	</Country>
	<Writer size="2">
		<Tag totalItems="47" movieCount="1" episodeCount="46" title="David Benioff">
			<Meta type="episode" size="2">
				<Media grandparentTitle="Game of Thrones" added="2018-06-28 14:16:54" art="/library/metadata/11935/art" thumb="/library/metadata/11935/thumb" title="A Man Without Honor" section="TV Shows" sectionId="2" ratingKey="11935" year="2012" banner="/library/metadata/11935/banner/" size="0"/>
				<Media grandparentTitle="Game of Thrones" added="2018-06-28 14:16:53" art="/library/metadata/11932/art" thumb="/library/metadata/11932/thumb" title="High Sparrow" section="TV Shows" sectionId="2" ratingKey="11932" year="2015" banner="/library/metadata/11932/banner/" size="0"/>
			</Meta>
			<Meta type="movie" size="1">
				<Media added="2018-03-19 18:49:06" art="/library/metadata/4254/art" thumb="/library/metadata/4254/thumb" title="X-Men Origins: Wolverine" section="Movies" sectionId="1" ratingKey="4254" year="2009" size="0"/>
			</Meta>
		</Tag>
		<Tag totalItems="38" episodeCount="38" title="Trey Parker">
			<Meta type="episode" size="2">
				<Media grandparentTitle="South Park" added="2018-10-17 22:26:08" art="/library/metadata/12965/art" thumb="/library/metadata/12965/thumb" title="Tegridy Farms" section="TV Shows" sectionId="2" ratingKey="12965" year="2018" banner="/library/metadata/12965/banner/" size="0"/>
				<Media grandparentTitle="South Park" added="2018-10-10 22:24:05" art="/library/metadata/12920/art" thumb="/library/metadata/12920/thumb" title="The Problem With a Poo" section="TV Shows" sectionId="2" ratingKey="12920" year="2018" banner="/library/metadata/12920/banner/" size="0"/>
			</Meta>
		</Tag>
	</Writer>
	<Actor size="2">
		<Tag totalItems="46" movieCount="46" title="Nicolas Cage">
			<Meta type="movie" size="2">
				<Media added="2018-08-27 11:40:55" art="/library/metadata/12508/art" thumb="/library/metadata/12508/thumb" title="Trespass" section="Movies" sectionId="1" ratingKey="12508" year="2011" size="0"/>
				<Media added="2018-08-27 11:25:43" art="/library/metadata/12502/art" thumb="/library/metadata/12502/thumb" title="Teen Titans Go! To the Movies" section="Movies" sectionId="1" ratingKey="12502" year="2018" size="0"/>
			</Meta>
		</Tag>
		<Tag totalItems="38" movieCount="38" title="Samuel L. Jackson">
			<Meta type="movie" size="2">
				<Media added="2018-08-24 10:11:03" art="/library/metadata/12356/art" thumb="/library/metadata/12356/thumb" title="Astro Boy" section="Movies" sectionId="1" ratingKey="12356" year="2009" size="0"/>
				<Media added="2018-07-21 16:12:58" art="/library/metadata/12063/art" thumb="/library/metadata/12063/thumb" title="Unbreakable" section="Movies" sectionId="1" ratingKey="12063" year="2000" size="0"/>
			</Meta>
		</Tag>
	</Actor>
	<Director size="2">
		<Tag totalItems="44" episodeCount="44" title="Randall Einhorn">
			<Meta type="episode" size="2">
				<Media grandparentTitle="Lodge 49" added="2018-09-24 22:07:52" art="/library/metadata/12812/art" thumb="/library/metadata/12812/thumb" title="Full Fathom Five" section="TV Shows" sectionId="2" ratingKey="12812" year="2018" banner="/library/metadata/12812/banner/" size="0"/>
				<Media grandparentTitle="Lodge 49" added="2018-09-04 21:22:53" art="/library/metadata/12553/art" thumb="/library/metadata/12553/thumb" title="Moments of Truth in Service" section="TV Shows" sectionId="2" ratingKey="12553" year="2018" banner="/library/metadata/12553/banner/" size="0"/>
			</Meta>
		</Tag>
		<Tag totalItems="40" episodeCount="40" title="Christopher McCulloch as Jackson Publick">
			<Meta type="episode" size="2">
				<Media grandparentTitle="The Venture Bros." added="2016-02-01 18:15:23" art="/library/metadata/1411/art" thumb="/library/metadata/1411/thumb" title="Shadowman 9: In the Cradle of Destiny" section="TV Shows" sectionId="2" ratingKey="1411" year="2008" banner="/library/metadata/1411/banner/" size="0"/>
				<Media grandparentTitle="The Venture Bros." added="2016-02-01 18:15:23" art="/library/metadata/1412/art" thumb="/library/metadata/1412/thumb" title="The Doctor is Sin" section="TV Shows" sectionId="2" ratingKey="1412" year="2008" banner="/library/metadata/1412/banner/" size="0"/>
			</Meta>
		</Tag>
	</Director>
	<Collection size="2">
		<Tag totalItems="20" movieCount="20" title="MCU">
			<Meta type="movie" size="2">
				<Media added="2018-07-07 18:02:15" art="/library/metadata/11956/art" thumb="/library/metadata/11956/thumb" title="Ant-Man and the Wasp" section="Movies" sectionId="1" ratingKey="11956" year="2018" size="0"/>
				<Media added="2018-04-28 13:38:02" art="/library/metadata/11490/art" thumb="/library/metadata/11490/thumb" title="Avengers: Infinity War" section="Movies" sectionId="1" ratingKey="11490" year="2018" size="0"/>
			</Meta>
		</Tag>
		<Tag totalItems="1" movieCount="1" title="Family">
			<Meta type="movie" size="1">
				<Media added="2018-03-24 18:22:39" art="/library/metadata/7189/art" thumb="/library/metadata/7189/thumb" title="Indian In The Cupboard, The" section="Movies" sectionId="1" ratingKey="7189" year="1995" size="0"/>
			</Meta>
		</Tag>
	</Collection>
	<Genre size="2">
		<Tag totalItems="679" showCount="46" movieCount="633" title="Drama">
			<Meta type="movie" size="2">
				<Media added="2018-10-11 01:40:00" art="/library/metadata/12928/art" thumb="/library/metadata/12928/thumb" title="Searching" section="Movies" sectionId="1" ratingKey="12928" year="2018" size="0"/>
				<Media added="2018-10-11 00:24:11" art="/library/metadata/12923/art" thumb="/library/metadata/12923/thumb" title="A Star Is Born" section="Movies" sectionId="1" ratingKey="12923" year="1954" size="0"/>
			</Meta>
			<Meta type="show" size="2">
				<Media added="2018-10-11 22:24:26" art="/library/metadata/12943/art" thumb="/library/metadata/12943/thumb" title="How to Get Away with Murder" section="TV Shows" sectionId="2" ratingKey="12943" year="2014" size="0"/>
				<Media added="2018-10-08 18:56:15" art="/library/metadata/12905/art" thumb="/library/metadata/12905/thumb" title="Manifest" section="TV Shows" sectionId="2" ratingKey="12905" size="0"/>
			</Meta>
		</Tag>
		<Tag totalItems="579" showCount="37" movieCount="542" title="Comedy">
			<Meta type="movie" size="2">
				<Media added="2018-10-19 13:27:41" art="/library/metadata/12972/art" thumb="/library/metadata/12972/thumb" title="Gremlins 2: The New Batch" section="Movies" sectionId="1" ratingKey="12972" year="1990" size="0"/>
				<Media added="2018-09-30 00:51:35" art="/library/metadata/12849/art" thumb="/library/metadata/12849/thumb" title="Rubber" section="Movies" sectionId="1" ratingKey="12849" year="2010" size="0"/>
			</Meta>
			<Meta type="show" size="2">
				<Media added="2018-09-04 21:10:46" art="/library/metadata/12548/art" thumb="/library/metadata/12548/thumb" title="Lodge 49" section="TV Shows" sectionId="2" ratingKey="12548" size="0"/>
				<Media added="2018-07-27 02:16:38" art="/library/metadata/12116/art" thumb="/library/metadata/12116/thumb" title="Orange Is the New Black" section="TV Shows" sectionId="2" ratingKey="12116" year="2013" size="0"/>
			</Meta>
		</Tag>
	</Genre>
	<Similar size="2">
		<Tag totalItems="60" movieCount="60" title="Fantastic Four">
			<Meta type="movie" size="2">
				<Media added="2018-08-27 09:42:43" art="/library/metadata/12464/art" thumb="/library/metadata/12464/thumb" title="Ghost Rider" section="Movies" sectionId="1" ratingKey="12464" year="2007" size="0"/>
				<Media added="2018-03-31 08:19:46" art="/library/metadata/11143/art" thumb="/library/metadata/11143/thumb" title="The Hunger Games: Mockingjay - Part 2" section="Movies" sectionId="1" ratingKey="11143" year="2015" size="0"/>
			</Meta>
		</Tag>
		<Tag totalItems="58" movieCount="58" title="The Jungle Book">
			<Meta type="movie" size="2">
				<Media added="2018-04-22 10:59:11" art="/library/metadata/11378/art" thumb="/library/metadata/11378/thumb" title="E.T. the Extra-Terrestrial" section="Movies" sectionId="1" ratingKey="11378" year="1982" size="0"/>
				<Media added="2018-03-24 21:54:37" art="/library/metadata/10840/art" thumb="/library/metadata/10840/thumb" title="The BFG" section="Movies" sectionId="1" ratingKey="10840" year="2016" size="0"/>
			</Meta>
		</Tag>
	</Similar>
	<Country size="2">
		<Tag movieCount="28" albumCount="86" showCount="85" episodeCount="1694" artistCount="3" trackCount="1026" photoCount="4" totalItems="3108" collectionCount="2" seasonCount="180">
			<Meta type="episode" size="2">
				<Media grandparentTitle="Doctor Who (2005)" added="2018-10-21 14:12:59" title="Rosa" sectionName="TV Shows" ratingKey="12976" year="2018" banner="/library/metadata/12976/banner/" sectionId="2" size="0"/>
				<Media grandparentTitle="Blindspot" added="2018-10-19 20:27:44" title="My Art Project" sectionName="TV Shows" ratingKey="12975" year="2018" banner="/library/metadata/12975/banner/" sectionId="2" size="0"/>
			</Meta>
			<Meta type="track" size="2">
				<Media grandparentTitle="The Glitch Mob" added="2018-03-06 15:40:06" title="Skullclub" parentTitle="Love Death Immortality" sectionName="Music" ratingKey="1764" year="2014" sectionId="3" size="0"/>
				<Media grandparentTitle="The Glitch Mob" added="2018-03-06 15:40:06" title="Becoming Harmonious" parentTitle="Love Death Immortality" sectionName="Music" ratingKey="1765" year="2014" sectionId="3" size="0"/>
			</Meta>
			<Meta type="season" size="2">
				<Media added="2018-10-18 15:46:53" parentTitle="Riverdale" sectionName="TV Shows" ratingKey="12967" sectionId="2" size="0"/>
				<Media added="2018-10-12 20:23:48" parentTitle="Blindspot" sectionName="TV Shows" ratingKey="12948" sectionId="2" size="0"/>
			</Meta>
			<Meta type="album" size="2">
				<Media added="2018-03-06 15:40:04" title="Love Death Immortality" parentTitle="The Glitch Mob" sectionName="Music" ratingKey="1761" studio="Glass Air" year="2014" sectionId="3" size="0"/>
				<Media added="2018-01-31 06:59:46" title="Glee: The Music, Presents The Warblers" parentTitle="The Warblers" sectionName="Music" ratingKey="1773" studio="Columbia" year="2011" sectionId="3" size="0"/>
			</Meta>
			<Meta type="show" size="2">
				<Media added="2018-10-11 22:24:26" title="How to Get Away with Murder" sectionName="TV Shows" contentRating="TV-14" ratingKey="12943" score="9.10000038147" studio="ABC (US)" year="2014" sectionId="2" size="0"/>
				<Media added="2018-10-08 18:56:15" title="Manifest" sectionName="TV Shows" contentRating="TV-14" ratingKey="12905" studio="NBC" sectionId="2" size="0"/>
			</Meta>
			<Meta type="movie" size="2">
				<Media added="2018-08-24 10:28:59" title="Valley Girl" sectionName="Movies" contentRating="R" ratingKey="12359" score="8.10000038147" studio="Atlantic Entertainment Group" year="1983" sectionId="1" size="0"/>
				<Media added="2018-08-11 10:20:37" title="Tag" sectionName="Movies" contentRating="R" ratingKey="12225" score="6.80000019073" studio="New Line Cinema" year="2018" sectionId="1" size="0"/>
			</Meta>
			<Meta type="photo" size="2">
				<Media added="2018-09-18 23:14:47" title="p_00721" sectionName="Photos" ratingKey="12798" year="2010" sectionId="4" size="0"/>
				<Media added="2018-09-18 23:14:47" title="p_00724" sectionName="Photos" ratingKey="12799" year="2010" sectionId="4" size="0"/>
			</Meta>
			<Meta type="artist" size="2">
				<Media added="2017-05-03 10:24:52" title="natives" sectionName="Music" ratingKey="1888" sectionId="3" size="0"/>
				<Media added="2017-05-03 10:23:47" title="[Unknown Artist]" sectionName="Music" ratingKey="1845" sectionId="3" size="0"/>
			</Meta>
			<Meta type="collection" size="2">
				<Media added="2018-07-11 18:59:26" title="MCU" sectionName="Movies" contentRating="PG-13" ratingKey="12007" sectionId="1" size="0"/>
				<Media added="2018-03-24 18:29:48" title="Family" sectionName="Movies" ratingKey="7421" sectionId="1" size="0"/>
			</Meta>
		</Tag>
		<Tag totalItems="1135" movieCount="1128" artistCount="7" title="USA">
			<Meta type="movie" size="2">
				<Media added="2018-10-19 13:27:41" title="Gremlins 2: The New Batch" sectionName="Movies" contentRating="PG-13" ratingKey="12972" score="6.90000009537" studio="Amblin Entertainment" year="1990" country="USA" sectionId="1" size="0"/>
				<Media added="2018-10-11 01:40:00" title="Searching" sectionName="Movies" contentRating="PG-13" ratingKey="12928" score="9.30000019073" studio="Bazelevs Production" year="2018" country="USA" sectionId="1" size="0"/>
			</Meta>
			<Meta type="artist" size="2">
				<Media added="2018-03-06 15:40:02" title="The Glitch Mob" sectionName="Music" ratingKey="1760" country="USA" sectionId="3" size="0"/>
				<Media added="2018-01-31 06:59:46" title="The Warblers" sectionName="Music" ratingKey="1772" country="USA" sectionId="3" size="0"/>
			</Meta>
		</Tag>
	</Country>
	<Score size="2">
		<Tag totalItems="201" showCount="5" movieCount="28" episodeCount="168" title="8.0">
			<Meta type="episode" size="2">
				<Media grandparentTitle="Manifest" added="2018-10-08 22:22:42" title="Turbulence" sectionName="TV Shows" ratingKey="12912" score="8.0" year="2018" banner="/library/metadata/12912/banner/" sectionId="2" size="0"/>
				<Media grandparentTitle="The Big Bang Theory" added="2018-09-27 19:49:10" title="The Wedding Gift Wormhole" sectionName="TV Shows" ratingKey="12827" score="8.0" year="2018" banner="/library/metadata/12827/banner/" sectionId="2" size="0"/>
			</Meta>
			<Meta type="movie" size="2">
				<Media added="2018-04-15 14:25:26" title="Borg vs McEnroe" sectionName="Movies" contentRating="R" ratingKey="11295" score="8.0" studio="Danish Film Institute" year="2017" country="Sweden" sectionId="1" size="0"/>
				<Media added="2018-03-24 19:13:55" title="Batman Returns" sectionName="Movies" contentRating="PG-13" ratingKey="9033" score="8.0" studio="Warner Bros. Pictures" year="1992" country="USA" sectionId="1" size="0"/>
			</Meta>
			<Meta type="show" size="2">
				<Media added="2018-10-05 06:18:08" title="The Man in the High Castle" sectionName="TV Shows" contentRating="TV-MA" ratingKey="12882" score="8.0" studio="Amazon" year="2015" sectionId="2" size="0"/>
				<Media added="2018-07-18 17:37:45" title="Who Is America?" sectionName="TV Shows" contentRating="TV-MA" ratingKey="12021" score="8.0" studio="Showtime" sectionId="2" size="0"/>
			</Meta>
		</Tag>
		<Tag totalItems="141" showCount="1" movieCount="19" episodeCount="121" title="7.0">
			<Meta type="episode" size="2">
				<Media grandparentTitle="The Purge" added="2018-10-09 22:23:04" title="The Forgotten" sectionName="TV Shows" ratingKey="12918" score="7.0" year="2018" banner="/library/metadata/12918/banner/" sectionId="2" size="0"/>
				<Media grandparentTitle="The Flash (2014)" added="2018-10-09 20:25:11" title="Nora" sectionName="TV Shows" ratingKey="12917" score="7.0" year="2018" banner="/library/metadata/12917/banner/" sectionId="2" size="0"/>
			</Meta>
			<Meta type="movie" size="2">
				<Media added="2018-09-08 19:37:26" title="The Best Man Holiday" sectionName="Movies" contentRating="R" ratingKey="12570" score="7.0" studio="Universal Pictures" year="2013" country="USA" sectionId="1" size="0"/>
				<Media added="2018-06-01 01:53:35" title="I Can Only Imagine" sectionName="Movies" contentRating="PG" ratingKey="11719" score="7.0" studio="Liddell Entertainment" year="2018" country="USA" sectionId="1" size="0"/>
			</Meta>
			<Meta type="show" size="1">
				<Media added="2016-11-03 00:03:06" title="Stan Against Evil" sectionName="TV Shows" contentRating="TV-MA" ratingKey="1049" score="7.0" studio="IFC" year="2016" sectionId="2" size="0"/>
			</Meta>
		</Tag>
	</Score>
	<Studio size="2">
		<Tag totalItems="95" movieCount="95" title="Warner Bros. Pictures">
			<Meta type="movie" size="2">
				<Media added="2018-10-11 00:24:11" title="A Star Is Born" sectionName="Movies" contentRating="Passed" ratingKey="12923" score="9.69999980927" studio="Warner Bros. Pictures" year="1954" country="USA" sectionId="1" size="0"/>
				<Media added="2018-08-27 11:25:43" title="Teen Titans Go! To the Movies" sectionName="Movies" contentRating="PG" ratingKey="12502" score="6.90000009537" studio="Warner Bros. Pictures" year="2018" country="USA" sectionId="1" size="0"/>
			</Meta>
		</Tag>
		<Tag totalItems="89" movieCount="89" title="Columbia Pictures">
			<Meta type="movie" size="2">
				<Media added="2018-10-11 00:25:00" title="Venom" sectionName="Movies" contentRating="PG-13" ratingKey="12926" studio="Columbia Pictures" year="2018" country="USA" sectionId="1" size="0"/>
				<Media added="2018-08-27 09:42:43" title="Ghost Rider" sectionName="Movies" contentRating="PG-13" ratingKey="12464" score="2.59999990463" studio="Columbia Pictures" year="2007" country="USA" sectionId="1" size="0"/>
			</Meta>
		</Tag>
	</Studio>
	<Contentrating size="2">
		<Tag totalItems="619" movieCount="619" title="R">
			<Meta type="movie" size="2">
				<Media added="2018-10-16 10:41:05" title="Whitney" sectionName="Movies" contentRating="R" ratingKey="12957" score="7.19999980927" studio="Lightbox Entertainment" year="2018" country="United Kingdom" sectionId="1" size="0"/>
				<Media added="2018-10-09 10:16:01" title="A Prayer Before Dawn" sectionName="Movies" contentRating="R" ratingKey="12913" score="9.30000019073" studio="Indochina Productions" year="2018" country="United Kingdom" sectionId="1" size="0"/>
			</Meta>
		</Tag>
		<Tag totalItems="436" movieCount="435" collectionCount="1" title="PG-13">
			<Meta type="movie" size="2">
				<Media added="2018-10-19 13:27:41" title="Gremlins 2: The New Batch" sectionName="Movies" contentRating="PG-13" ratingKey="12972" oldSize="0" score="6.90000009537" studio="Amblin Entertainment" year="1990" country="USA" sectionId="1" size="0"/>
				<Media added="2018-10-11 01:40:00" title="Searching" sectionName="Movies" contentRating="PG-13" ratingKey="12928" oldSize="0" score="9.30000019073" studio="Bazelevs Production" year="2018" country="USA" sectionId="1" size="0"/>
			</Meta>
			<Meta type="collection" size="1">
				<Media added="2018-07-11 18:59:26" title="MCU" sectionName="Movies" contentRating="PG-13" ratingKey="12007" oldSize="0" sectionId="1" size="0"/>
			</Meta>
		</Tag>
	</Contentrating>
</MediaContainer>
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

## /stats/library/growth

Data related to library growth, returned in chronological order

### Accepted headers:

All headers below are optional

"Interval" - Number of days' records to return. Can be used with a start or end date.

"Start" - The start date to collect records from. Defaults to 1900-01-01.

"End" - The end date to collect records from. Defaults to the current date/time.

"Container-Size" - How many meta items to return?

"Container-Start" - Record offset to start from

"Type" - One of "movie/episode/track", used to filter for a specific meta type.

Output format:
```
<MediaContainer size="3" version="1.1.105">
	<Year totalAdded="865" movieCount="865" value="2016" size="1">...</Year>
	<Year movieCount="392" episodeCount="680" value="2017" trackCount="972" totalAdded="10795" size="11">...</Year>
	<Year movieCount="234" episodeCount="912" value="2018" trackCount="53" totalAdded="6600" size="10">
		<Month movieCount="34" episodeCount="68" value="01" trackCount="13" totalAdded="115" size="25">
			<Day totalAdded="4" movieCount="2" episodeCount="2" value="02">
				<Added grandparentTitle="Inside No. 9" art="/library/metadata/793/art" thumb="/library/metadata/793/thumb" title="Zanzibar" addedAt="2018-01-02 17:52:48" grandparentGenre="Comedy|Drama" year="2018" ratingKey="793" parentGenre="791" parentId="792" type="episode"/>
				<Added genres="Biography|Comedy" art="/library/metadata/6991/art" thumb="/library/metadata/6991/thumb" title="Battle of the Sexes" addedAt="2018-01-02 14:45:38" year="2017" ratingKey="6991" country="United Kingdom" type="movie"/>
				<Added genres="Biography|Drama" art="/library/metadata/6992/art" thumb="/library/metadata/6992/thumb" title="Breathe" addedAt="2018-01-02 14:36:40" year="2017" ratingKey="6992" country="United Kingdom" type="movie"/>
				<Added grandparentTitle="60 Days In" art="/library/metadata/465/art" thumb="/library/metadata/465/thumb" title="The Beginning of the End" addedAt="2018-01-02 01:52:16" grandparentGenre="Documentary|Reality" year="2018" ratingKey="465" parentGenre="463" parentId="464" type="episode"/>
			</Day>
			<Day totalAdded="2" episodeCount="2" value="03">...</Day>
			<Day totalAdded="2" episodeCount="2" value="04">...</Day>
			<Day totalAdded="11" movieCount="10" episodeCount="1" value="05">...</Day>
			<Day totalAdded="3" movieCount="1" episodeCount="2" value="07">...</Day>
			<Day totalAdded="2" movieCount="2" value="08">...</Day>
			<Day totalAdded="4" movieCount="2" episodeCount="2" value="09">...</Day>
			<Day totalAdded="4" movieCount="1" episodeCount="3" value="10">...</Day>
			<Day totalAdded="3" episodeCount="3" value="11">...</Day>
			<Day totalAdded="3" movieCount="1" episodeCount="2" value="12">...</Day>
			<Day totalAdded="1" movieCount="1" value="13">...</Day>
			<Day totalAdded="5" episodeCount="5" value="14">...</Day>
			<Day totalAdded="5" movieCount="2" episodeCount="3" value="16">...</Day>
			<Day totalAdded="3" episodeCount="3" value="17">...</Day>
			<Day totalAdded="4" episodeCount="4" value="18">...</Day>
			<Day totalAdded="15" episodeCount="15" value="19">...</Day>
			<Day totalAdded="2" episodeCount="2" value="21">...</Day>
			<Day totalAdded="5" movieCount="1" episodeCount="4" value="23">...</Day>
			<Day totalAdded="2" episodeCount="2" value="24">...</Day>
			<Day totalAdded="3" episodeCount="3" value="25">...</Day>
			<Day totalAdded="3" movieCount="2" episodeCount="1" value="26">...</Day>
			<Day totalAdded="1" movieCount="1" value="27">...</Day>
			<Day totalAdded="3" movieCount="1" episodeCount="2" value="28">...</Day>
			<Day totalAdded="5" movieCount="2" episodeCount="3" value="30">...</Day>
			<Day trackCount="13" totalAdded="20" movieCount="5" episodeCount="2" value="31">...</Day>
		</Month>
		<Month totalAdded="178" movieCount="19" episodeCount="44" value="02" size="26">...</Month>
		<Month movieCount="38" episodeCount="84" value="03" trackCount="40" totalAdded="340" size="30">...</Month>
		<Month totalAdded="499" movieCount="26" episodeCount="133" value="04" size="27">...</Month>
		<Month totalAdded="628" movieCount="21" episodeCount="108" value="05" size="29">...</Month>
		<Month totalAdded="755" movieCount="12" episodeCount="115" value="06" size="24">...</Month>
		<Month totalAdded="818" movieCount="10" episodeCount="53" value="07" size="24">...</Month>
		<Month totalAdded="948" movieCount="53" episodeCount="77" value="08" size="27">...</Month>
		<Month totalAdded="1120" movieCount="11" episodeCount="161" value="09" size="28">...</Month>
		<Month totalAdded="1199" movieCount="10" episodeCount="69" value="10" size="18">...</Month>
	</Year>
</MediaContainer>
```
