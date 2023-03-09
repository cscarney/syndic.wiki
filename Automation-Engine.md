# Automation Engine
> **Note** This document describes a feature which has not yet been released. You can test it if you are running a build from the `master` branch.
**The format is subject to change until the feature is released.**

Syndic contains experimental support for automatically performing actions when new articles arrive. There is not currently a UI for this feature, so you will need to manually create an `automation.json` file in your application directory.

If Syndic is installed on your local system, you should probably place this file in `~/.local/share/syndic/syndic`. If Syndic is running in a flatpak container, you should place this file in `~/.var/app/com.rocksandpaper.syndic/data/syndic/syndic`.

## File Format
The `automation.json` file contains a top-level array of objects, where each object is a *rule definition*. The currently supported fields for rule definitions are:
* `matchField` - an integer specifying a match field:
	* 0 - match everything (the default, applies to every new article)
	* 1 - match feed name (exact match)
	* 2 - match author (substring match, case insensitive)
	* 3 - match article title (substring match, case insensitive)
* `matchValue` - a string to match (ignored if matchField is 0)
* `shouldMarkRead` - bool, mark matching articles as read (default false)
* `shouldMarkStarred` - bool, mark matching articles as starred (default false)
* `shellScript` - string, a shell script to run (see "Shell Scripts" below)

## Shell Scripts
The automation engine runs the contents of the `shellScript` property for each matching article using `/bin/sh`.

The following environment variables are set:
* `SYNDIC_ARTICLE_TITLE` - The title of the article
* `SYNDIC_ARTICLE_AUTHOR` - The author of the article
* `SYNDIC_ARTICLE_FEED` - The name of the feed
* `SYNDIC_ARTICLE_LINK` - The web URL of the article

### Shell Scripts in Flatpak
If you are running Syndic in a flatpak container, the shell script will run in the *flatpak environment* and will not have access to the host.

To interact with the flatpak portal interface or other allowed dbus services, you can use the `gdbus`, `qdbus`, or `dbus-send` commands.  For example, to post an OSD notification for every new article:

```json
[
	{
		"shellScript": "gdbus call --session --dest org.freedesktop.Notifications --object-path /org/freedesktop/Notifications --method org.freedesktop.Notifications.Notify \"\" 0 \"\" \"$SYNDIC_ARTICLE_FEED\" \"$SYNDIC_ARTICLE_TITLE\" [] {} 10000"
	}
]
```

## Examples

Automatically star xkcd comics:
```json
[
	{
		"matchField": 1,
		"matchValue": "xkcd",
		"shouldMarkStarred": true
	}
]
```

Automatically open articles that include "puppy" or "kitten" in the title:
```json
[
	{
		"matchField": 3,
		"matchValue": "puppy",
		"shellScript": "xdg-open \"$SYNDIC_ARTICLE_LINK\""
	},
	{
		"matchField": 3,
		"matchValue": "kitten",
		"shellScript": "xdg-open \"$SYNDIC_ARTICLE_LINK\""
	}
]
```
