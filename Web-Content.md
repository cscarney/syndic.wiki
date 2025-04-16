> ***NOTE*** This page describes features that have not yet been released and may not apply to the current version of Syndic

# Web Content in Syndic

## When to use web content

Syndic allows you to download the full content of articles directly from their source websites, 
even when the feed only provides summaries. This provides a consistent reading experience within
the application and allows articles to be read offline. Syndic's web content feature works much
like the "reader mode" in the web browser, displaying only the article text extracted from the
web page.

This feature is not enabled by default because it comes with significant downsides:

1. **Speed** - Downloading web content takes additional time
2. **Reliability** - Extracting article content from the web is based on heuristics that don't 
work 100% of the time. Some websites may also block content extraction, particularly if you are 
downloading a lot of articles.
3. **Data usage** - Downloading full web content uses much more bandwidth. In many cases a single 
article web page is larger than the entire RSS feed.

In general, if a full-content feed is available, you should use that. Web content is a best-effort 
work-around for sites that provide low-quality feeds.

## Display web content for an individual article

Any article can be viewed with its web content on demand:

1. Open the article
2. Click the "Show Web Content" option in the menu
3. Syndic will try to download the web page for the article and display the full article content. If Syndic 
fails to process the page, it will fall back to the feed content.
4. When showing web content, the article menu will also have a "Reload Web Content" option.

### Add a feed that uses web content

To enable web content for a newly-added feed, select the "Always load web content" box on the Add Content page.
With this option enabled, Syndic will open every article from that feed in web content mode.

## Select existing feeds to use web content

You can choose which of your existing feeds should use web content:

1. Go to Settings
2. Under "Web content" click "Configure..."
3. A dialog will appear with a checklist of all your feeds
4. Check the feeds for which you want to use web content

## Decide when web content is downloaded

You can control when Syndic downloads web content.

1. Open the web content configuration dialog (see above)
2. At the bottom, find the "Download articles:" dropdown
3. Choose between two options:
   - **When opened** - The default option. Only downloads article content when you view it for the first time. 
   This is the recommended setting if you have a reliable internet connection.
   - **With feed updates** - Feeds that use web content will automatically download content for every article 
   as soon as Syndic becomes aware of it. This option is useful if you need all of your articles to be available
   for offline reading.