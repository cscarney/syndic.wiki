# How Feed Updates Work

Syndic periodically downloads an RSS or Atom feed from each site in your collection. If you add a feed using a URL that points to a web site rather than a feed, Syndic will parse the content of the web site looking for feed links. If a feed is found, the URL is updated to point to the feed.

## Per-feed update settings

These options can be configured when adding a new feed, or they can be updated by choosing the "Edit..." option in the overflow menu of the feed page.

### Always load web content

This option is intended for feeds that do not provide useful article content. When this option is enabled, Syndic will attempt to extract article content from the web whenever an article from this feed is opened for the first time. If Syndic fails to get article content from the web, it will fall back to the feed content.

Loading web content requires you to have an active internet connection while reading articles. If you plan on reading articles offline, you can modify the behavior of this feature by selecting "Download web content for offline viewing" in the global settings.

### Fetch updates

This controls whether, and how often, this feed is updated. The default is "Use global setting", which will fall back to the value from the application settings.

This setting only affects scheduled updates. Manual updates (including the global "Fetch updates on application start" setting) will still be triggered even if you select "Never".

### Delete old items

This controls whether old items from this feed are removed from your collection, and how old an item has to be before it is deleted. The default is "Use global setting", which will fall back to the value from the application settings.

Starred items are never deleted, regardless of this setting.


## Global Options that Affect Updates

These options are found under the "Settings" page at the bottom of the sidebar.

### Fetch updates on application start

This will trigger an update on every feed every time the application is launched, regardless of whether the feed has been updated recently. This is particularly useful if you do not have Syndic configured to run in the background. 

Feeds that were scheduled to update while the application was not running will always update when the application starts, regardless of this setting.

### Fetch updates automatically every (n) minutes

This setting controls whether, and how often, feeds are checked for updates. This setting provides a default update interval that can be overridden by per-feed settings.

### Run in background

This setting controls whether Syndic continues checking for updates when the application window is closed. If this option is enabled, Syndic will run in the background and continue performing scheduled updates. If your desktop configuration supports system tray icons, an icon will be displayed in the system tray that will allow you to open the application window or quit the application.

When this option is enabled, Syndic will attempt to configure its background service (`syndic --background`) to launch when you log in to your desktop session.

### Download web content for offline viewing

This setting is intended for people who want to read articles offline. It only affects feeds that are set to "Always load web content". With this option enabled, Syndic will attempt to download the web content for every article at update-time rather than on-demand when opening an article.

Enabling this behavior may trigger server-side security measures on some sites. If Syndic fails to load web content during the feed update, it will fall back to loading content on-demand (as it would if this option were not enabled).

### Delete old items

This setting controls whether old items are deleted, and how old an item has to be before it is deleted from your collection. It provides a default expiration policy that can be overridden by per-feed settings.

Starred items are never deleted, regardless of this setting.