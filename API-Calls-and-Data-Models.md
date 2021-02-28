|field|type|description|
|-----|----|-----------|
|category|Category Enum|The organization that has issued a specific rating|
|content_descriptions|String|Array of Age Rating Content Description IDs|
|rating|Rating Enum|The title of an age rating|
|rating_cover_url|String|The url for the image of a age rating|
|synopsis|String|A free text motivating a rating|


|field|type|description|
|-----|----|-----------|
|alpha_channel|boolean|
|animated|boolean|
|checksum|uuid|Hash of the object|
|game|Reference ID for Game|The game this artwork is associated with|
|height|Integer|The height of the image in pixels|
|image_id|String|The ID of the image used to construct an IGDB image link|
|url|String|The website address (URL) of the item|
|width|Integer|The width of the image in pixels|






|field|type|description|
|:-:|:-:|:-:|
|category|Category Enum|The organization that has issued a specific rating|
|content_descriptions|String|Array of Age Rating Content Description IDs|
|rating|Rating Enum|The title of an age rating|
|rating_cover_url|String|The url for the image of a age rating|
|synopsis|String|A free text motivating a rating|



|field|type|description|
|:-:|:-:|:-:|
|alpha_channel|boolean||
|animated|boolean||
|checksum|uuid|Hash of the object|
|game|Reference ID for Game|The game this artwork is associated with|
|height|Integer|The height of the image in pixels|
|image_id|String|The ID of the image used to construct an IGDB image link|
|url|String|The website address (URL) of the item|
|width|Integer|The width of the image in pixels|



|field|type|description|
|:-:|:-:|:-:|
|akas|Array of Strings|Alternative names for a character|
|checksum|uuid|Hash of the object|
|country_name|String|A characters country of origin|
|created_at|Unix Time Stamp|Date this was initially added to the IGDB database|
|description|String|A text describing a character|
|games|Array of Game IDs||
|gender|Gender Enum||
|mug_shot|Reference ID for Character Mug Shot|An image depicting a character|
|name|String||
|slug|String|"A url-safe| unique| lower-case version of the name|"
|species|Species Enum||
|updated_at|Unix Time Stamp|The last date this entry was updated in the IGDB database|
|url|String|The website address (URL) of the item|



|field|type|description|
|:-:|:-:|:-:|
|alpha_channel|boolean||
|animated|boolean||
|checksum|uuid|Hash of the object|
|game|Reference ID for Game|The game this cover is associated with|
|height|Integer|The height of the image in pixels|
|image_id|String|The ID of the image used to construct an IGDB image link|
|url|String|The website address (URL) of the item|
|width|Integer|The width of the image in pixels|

|field|type|description|
|:-:|:-:|:-:|
|age_ratings|Array of Age Rating IDs|The PEGI rating|
|aggregated_rating|Double|Rating based on external critic scores|
|aggregated_rating_count|Integer|Number of external critic scores|
|alternative_names|Array of Alternative Name IDs|Alternative names for this game|
|artworks|Array of Artwork IDs|Artworks of this game|
|bundles|Array of Game IDs|The bundles this game is a part of|
|category|Category Enum|The category of this game|
|checksum|uuid|Hash of the object|
|collection|Reference ID for Collection|The series the game belongs to|
|cover|Reference ID for Cover|The cover of this game|
|created_at|Unix Time Stamp|Date this was initially added to the IGDB database|
|dlcs|Array of Game IDs|DLCs for this game|
|expansions|Array of Game IDs|Expansions of this game|
|external_games|Array of External Game IDs|External IDs this game has on other services|
|first_release_date|Unix Time Stamp|The first release date for this game|
|follows|Integer|Number of people following a game|
|franchise|Reference ID for Franchise|The main franchise|
|franchises|Array of Franchise IDs|Other franchises the game belongs to|
|game_engines|Array of Game Engine IDs|The game engine used in this game|
|game_modes|Array of Game Mode IDs|Modes of gameplay|
|genres|Array of Genre IDs|Genres of the game|
|hypes|Integer|Number of follows a game gets before release|
|involved_companies|Array of Involved Company IDs|Companies who developed this game|
|keywords|Array of Keyword IDs|Associated keywords|
|multiplayer_modes|Array of Multiplayer Mode IDs|Multiplayer modes for this game|
|name|String||
|parent_game|Reference ID for Game|"If a DLC| expansion or part of a bundle| this is the main game or bundle|"
|platforms|Array of Platform IDs|Platforms this game was released on|
|player_perspectives|Array of Player Perspective IDs|The main perspective of the player|
|rating|Double|Average IGDB user rating|
|rating_count|Integer|Total number of IGDB user ratings|
|release_dates|Array of Release Date IDs|Release dates of this game|
|screenshots|Array of Screenshot IDs|Screenshots of this game|
|similar_games|Array of Game IDs|Similar games|
|slug|String|"A url-safe| unique| lower-case version of the name|"
|standalone_expansions|Array of Game IDs|Standalone expansions of this game|
|status|Status Enum|The status of the games release|
|storyline|String|A short description of a games story|
|summary|String|A description of the game|
|tags|Array of Tag Numbers|Related entities in the IGDB API|
|themes|Array of Theme IDs|Themes of the game|
|total_rating|Double|Average rating based on both IGDB user and external critic scores|
|total_rating_count|Integer|Total number of user and external critic scores|
|updated_at|Unix Time Stamp|The last date this entry was updated in the IGDB database|
|url|String|The website address (URL) of the item|
|version_parent|Reference ID for Game|"If a version| this is the main game|"
|version_title|String|Title of this version (i.e Gold edition)|
|videos|Array of Game Video IDs|Videos of this game|
|websites|Array of Website IDs|Websites associated with this game|




|field|type|description|
|:-:|:-:|:-:|
|checksum|uuid|Hash of the object|
|created_at|Unix Time Stamp|Date this was initially added to the IGDB database|
|name|String||
|slug|String|"A url-safe| unique| lower-case version of the name|"
|updated_at|Unix Time Stamp|The last date this entry was updated in the IGDB database|
|url|String|The website address (URL) of the item|
