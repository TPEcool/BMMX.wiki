Formatted as **parameter** _type_ - detailed description.

# Track data
* **TrackIDPrefix** *string* - the prefix of all track IDs. It works like this: prefix_SongID
* **Tracks** *{string}* - song IDs.
* **TrackLen** *{string}* - song lengths. If the amount of minutes is a single digit (including 0), formatted as **m:ss**. Otherwise should be formatted as **mm:ss**.
* **TrackImgSmall** *{string}* - all filenames of the small square images. Including extension, excluding path.
* **TrackImgLarge** *{string}* - all filenames of the large 4:3 images. Same rules as the small images.
* **TrackDescs** _{string}_ - all track descriptions.
* **TrackNames** _{string}_ - all full (>3 chars) track names.
* **TrackSmallNames** _{string}_ - the short names (<20 characters) of the tracks.
* **TrackAuthors** _{string}_ - track authors. For middle names/nicknames, use the ‘ symbol instead of “ which causes errors. Adding a comma will, in BEE2, change “Author:” to “Authors:”.
* **TrackFiles** _{string}_ - full track filenames, not including the path but including the extension.
* **TrackSamples** _{string}_ - 10s sample filenames. The same rules apply here.
# Suggestions, package info and groups
* **TrackStyleSuggestion** _string_-  the suggested style. Refer to the Styles section of this document to find out about the valid styles.
* **suggestionsEnabled** _boolean_ - Self-explanatory. Set to true to enable styled suggestions. You can alternatively set TrackStyleSuggestion to nil to disable suggestions..
* **Group** _string_ - the group of your music.
* **PackageID** _string_ - software ID of the package. Not visible in the GUI unless Developer mode is enabled.
* **PackageName** _string_ - GUI package name. Only visible in package settings.
* **PackageDesc** _string_ - GUI package description. Only visible in package settings.
* **generateNewPackage** _boolean_ - set to true to generate a complete info.txt, set to false to generate only a section of it. Useful for adding tracks to different group, but via a single package.
* **onlyGenerateSuggestions** _boolean_ - set to true to only generate new suggestions. Useful for your tracks to be suggested in several different styles.
