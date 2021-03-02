![](https://github.com/DrewBaby/MercuryMontego/blob/main/ProjectImg/Gameclub_DB_Diagram.png)

-----------------------------------------------------------------------------------------------
The SQL to create the above schema is:

CREATE TABLE [userAccount] (
  [pKey] int PRIMARY KEY IDENTITY(1, 1),
  [userID] nvarchar(255) UNIQUE NOT NULL,
  [userName] nvarchar(255) UNIQUE NOT NULL,
  [membershipStatusID] int NOT NULL,
  [firstName] nvarchar(255),
  [lastName] nvarchar(255),
  [email] nvarchar(255) UNIQUE NOT NULL,
  [addressStreet] nvarchar(255),
  [addressStreet2] nvarchar(255),
  [addressCity] nvarchar(255),
  [addressState] nvarchar(255),
  [addressZipCode] nvarchar(255),
  [created_at] timestamp
)
GO

CREATE TABLE [membershipStatus] (
  [pKey] int PRIMARY KEY IDENTITY(1, 1),
  [membershipStatusID] int UNIQUE NOT NULL,
  [description] nvarchar(255) UNIQUE NOT NULL
)
GO

CREATE TABLE [userGamerTags] (
  [pKey] int PRIMARY KEY IDENTITY(1, 1),
  [userID] nvarchar(255) NOT NULL,
  [gamerTag] nvarchar(255) NOT NULL
)
GO

CREATE TABLE [personalUserTrackedGames] (
  [pKey] int PRIMARY KEY IDENTITY(1, 1),
  [userID] nvarchar(255) NOT NULL,
  [gameID] nvarchar(255) NOT NULL
)
GO

CREATE TABLE [videoGameMain] (
  [pKey] int PRIMARY KEY IDENTITY(1, 1),
  [gameID] nvarchar(255) UNIQUE NOT NULL,
  [gameTitle] nvarchar(255) NOT NULL,
  [summary] nvarchar(max),
  [storyline] nvarchar(max),
  [cover] int,
  [category] int,
  [gameStatus] nvarchar(255),
  [aggregatedRating] decimal,
  [aggregatedRatingCount] int,
  [firstReleaseDate] datetime,
  [versionTitle] nvarchar(255),
  [url] nvarchar(255),
  [createdAt] datetime,
  [updatedAt] datetime
)
GO

CREATE TABLE [alternativeGameNames] (
  [pKey] int PRIMARY KEY IDENTITY(1, 1),
  [gameID] nvarchar(255) NOT NULL,
  [gameTitle] nvarchar(255),
  [altName] nvarchar(255),
  [checkSum] nvarchar(255)
)
GO

CREATE TABLE [videoGameGameModes] (
  [pKey] int PRIMARY KEY IDENTITY(1, 1),
  [gameID] nvarchar(255) NOT NULL,
  [gameModeName] nvarchar(255),
  [gameModeURL] nvarchar(255),
  [createdAt] datetime,
  [updatedAt] datetime,
  [slug] nvarchar(255)
)
GO

CREATE TABLE [videoGameScreenshot] (
  [pKey] int PRIMARY KEY IDENTITY(1, 1),
  [gameID] nvarchar(255) NOT NULL,
  [alphaChannel] bit,
  [animated] bit,
  [url] nvarchar(255),
  [height] int,
  [width] int
)
GO

CREATE TABLE [videoGameUserContent] (
  [pKey] int PRIMARY KEY IDENTITY(1, 1),
  [userID] nvarchar(255) NOT NULL,
  [gameID] nvarchar(255) NOT NULL,
  [userRating] decimal NOT NULL,
  [userReview] nvarchar(255) NOT NULL
)
GO

CREATE TABLE [videoGameCharacters] (
  [pKey] int IDENTITY(1, 1),
  [gameID] nvarchar(255) NOT NULL,
  [characterID] nvarchar(255) PRIMARY KEY,
  [mugShotID] int,
  [name] nvarchar(255),
  [species] int,
  [countryName] nvarchar(255),
  [description] nvarchar(255),
  [gender] int
)
GO

CREATE TABLE [videoGameCharacterAlias] (
  [pkey] int PRIMARY KEY IDENTITY(1, 1),
  [characterID] nvarchar(255),
  [aliasName] nvarchar(255)
)
GO

CREATE TABLE [characterMugShots] (
  [pKey] int PRIMARY KEY IDENTITY(1, 1),
  [imageID] int,
  [alphaChannel] bit,
  [animated] bit,
  [url] nvarchar(255),
  [height] int,
  [width] int
)
GO

CREATE TABLE [characterAppearGames] (
  [pKey] int IDENTITY(1, 1),
  [characterID] nvarchar(255) PRIMARY KEY,
  [gameID] nvarchar(255)
)
GO

CREATE TABLE [videoGamePlatforms] (
  [pKey] int PRIMARY KEY IDENTITY(1, 1),
  [gameID] nvarchar(255) NOT NULL,
  [platform] nvarchar(255)
)
GO

CREATE TABLE [videoGameGenres] (
  [pKey] int PRIMARY KEY IDENTITY(1, 1),
  [gameID] nvarchar(255) NOT NULL,
  [genreName] nvarchar(255),
  [slug] nvarchar(255),
  [url] nvarchar(255),
  [checksum] nvarchar(255),
  [createdAt] datetime,
  [updatedAt] datetime
)
GO

CREATE TABLE [videoGameMultiplayerMode] (
  [pKey] int PRIMARY KEY IDENTITY(1, 1),
  [gameID] nvarchar(255) NOT NULL,
  [campaignCoop] bit,
  [dropIn] bit,
  [lanCoop] bit,
  [offlineCoop] bit,
  [offlineCoopMax] int,
  [onlineCoop] bit,
  [onlineCoopMax] int,
  [onlineMax] int,
  [splitscreen] bit,
  [splitscreenOnline] bit
)
GO

CREATE TABLE [videoGameThemes] (
  [pKey] int PRIMARY KEY IDENTITY(1, 1),
  [gameID] nvarchar(255) NOT NULL,
  [themeName] nvarchar(255),
  [themeSlug] nvarchar(255),
  [url] nvarchar(255),
  [createdAt] datetime,
  [updatedAt] datetime
)
GO

CREATE TABLE [videoGameArtwork] (
  [pKey] int PRIMARY KEY IDENTITY(1, 1),
  [gameID] nvarchar(255) NOT NULL,
  [imageID] nvarchar(255) NOT NULL,
  [alphaChannel] bit,
  [animated] bit,
  [height] int,
  [width] int,
  [url] nvarchar(255)
)
GO

CREATE TABLE [videoGameKeywords] (
  [pKey] int PRIMARY KEY IDENTITY(1, 1),
  [gameID] nvarchar(255) NOT NULL,
  [keyword] nvarchar(255)
)
GO

CREATE TABLE [videoGameInvolvedCompanies] (
  [pKey] int PRIMARY KEY IDENTITY(1, 1),
  [gameID] nvarchar(255) NOT NULL,
  [companyName] nvarchar(255),
  [parentCompany] nvarchar(255),
  [startDate] datetime,
  [url] nvarchar(255),
  [country] nvarchar(255),
  [description] nvarchar(255)
)
GO

ALTER TABLE [videoGameScreenshot] ADD FOREIGN KEY ([gameID]) REFERENCES [videoGameMain] ([gameID])
GO

ALTER TABLE [videoGameArtwork] ADD FOREIGN KEY ([gameID]) REFERENCES [videoGameMain] ([gameID])
GO

ALTER TABLE [userAccount] ADD FOREIGN KEY ([membershipStatusID]) REFERENCES [membershipStatus] ([membershipStatusID])
GO

ALTER TABLE [userGamerTags] ADD FOREIGN KEY ([userID]) REFERENCES [userAccount] ([userID])
GO

ALTER TABLE [personalUserTrackedGames] ADD FOREIGN KEY ([userID]) REFERENCES [userAccount] ([userID])
GO

ALTER TABLE [personalUserTrackedGames] ADD FOREIGN KEY ([gameID]) REFERENCES [videoGameMain] ([gameID])
GO

ALTER TABLE [alternativeGameNames] ADD FOREIGN KEY ([gameID]) REFERENCES [videoGameMain] ([gameID])
GO

ALTER TABLE [videoGameGameModes] ADD FOREIGN KEY ([gameID]) REFERENCES [videoGameMain] ([gameID])
GO

ALTER TABLE [videoGameUserContent] ADD FOREIGN KEY ([userID]) REFERENCES [userAccount] ([userID])
GO

ALTER TABLE [videoGameUserContent] ADD FOREIGN KEY ([gameID]) REFERENCES [videoGameMain] ([gameID])
GO

ALTER TABLE [videoGameCharacters] ADD FOREIGN KEY ([gameID]) REFERENCES [videoGameMain] ([gameID])
GO

ALTER TABLE [videoGameCharacterAlias] ADD FOREIGN KEY ([characterID]) REFERENCES [videoGameCharacters] ([characterID])
GO

ALTER TABLE [videoGamePlatforms] ADD FOREIGN KEY ([gameID]) REFERENCES [videoGameMain] ([gameID])
GO

ALTER TABLE [videoGameGenres] ADD FOREIGN KEY ([gameID]) REFERENCES [videoGameMain] ([gameID])
GO

ALTER TABLE [videoGameMultiplayerMode] ADD FOREIGN KEY ([gameID]) REFERENCES [videoGameMain] ([gameID])
GO

ALTER TABLE [videoGameThemes] ADD FOREIGN KEY ([gameID]) REFERENCES [videoGameMain] ([gameID])
GO

ALTER TABLE [videoGameKeywords] ADD FOREIGN KEY ([gameID]) REFERENCES [videoGameMain] ([gameID])
GO

ALTER TABLE [videoGameInvolvedCompanies] ADD FOREIGN KEY ([gameID]) REFERENCES [videoGameMain] ([gameID])
GO

ALTER TABLE [videoGameCharacters] ADD FOREIGN KEY ([mugShotID]) REFERENCES [characterMugShots] ([imageID])
GO

ALTER TABLE [videoGameCharacters] ADD FOREIGN KEY ([characterID]) REFERENCES [characterAppearGames] ([characterID])
GO
