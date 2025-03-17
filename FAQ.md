PressForward is a free plugin that provides an editorial workflow for content aggregation and curation within the WordPress Dashboard. It is designed for bloggers and editorial teams who wish to collect, discuss, and share content from a variety of sources on the open web.

PressForward uses RSS and Atom feeds, and a bookmarklet, to aggregate content and then allows you to read, discuss, select, and republish items on your own WordPress site.

Here’s a list of frequently asked questions about the plugin:

*   [Will PressForward aggregate all types of content?](#will-pressforward-aggregate-all-types-of-content)
*   [Who can see my feed subscriptions?](#who-can-see-my-feed-subscriptions)
*   [Can I choose what to publish?](#can-i-choose-what-to-publish)
*   [How does PressForward compare to other plugins?](#how-does-pressforward-compare-to-other-plugins)
*   [Will PressForward work with my theme?](#will-pressforward-work-with-my-theme)
*   [Can I change the way the item looks on my site?](#can-i-change-the-way-the-item-looks-on-my-site)
*   [Am I allowed to republish content created by other people?](#am-i-allowed-to-republish-content-created-by-other-people)
*   [How can I attribute content to the original author and source?](#how-can-i-attribute-content-to-the-original-author-and-source)
*   [Can you point me to some publications that use PressForward?](#can-you-point-me-to-some-publications-that-use-pressforward)
*   [Will PressForward work on a multisite or network site?](#will-pressforward-work-on-a-multisite-or-network-site)
*   [How often does PressForward refresh and check for more sources?](#how-often-does-pressforward-refresh-and-check-for-more-sources)
*   [Why isn't my site retrieving content from a feed?](#why-isnt-my-site-retrieving-content-from-a-feed)
*   [Why do I see short excerpts from some articles and the full content of others?](#why-do-i-see-short-excerpts-from-some-articles-and-the-full-content-of-others)
*   [Where can I find more extensive documentation?](#where-can-i-find-more-extensive-documentation)
*   [Who built PressForward?](#who-built-pressforward)
*   [I’ve got a question not listed here. How can I get an answer?](#ive-got-a-question-not-listed-here-how-can-i-get-an-answer)

##### **Will PressForward aggregate all types of content?**

> Yes, PressForward will aggregate any content sent via an RSS or Atom feed, including video and images and tweets published with Tumblr, Pinterest, YouTube, or Twitter. You also can add any content from the open web using our [Nominate This bookmarklet](user-manual/installing-and-using-the-nominate-this-bookmarklet.html#using-the-bookmarklet).

##### **Who can see my feed subscriptions?**

> Only users with access to your WordPress Dashboard and appropriate permissions can view the feeds added to PressForward. [Learn more about user permissions here](user-manual/preferences.html#user-control).

##### **Can I choose what to publish?**

> Yes. PressForward is not an autoblogger. PressForward allows you to select the aggregated content you want to appear on your site. [Learn more about the reading and selection workflow here](user-manual/using-the-all-content-page-how-to-read-nominate-and-add-comments-to-items.md).

##### **How does PressForward compare to other plugins?**

> ![A matrix showing the features of PressForward compared to the features of other plugins](assets/Screen Shot 2017-11-14 at 10.36.46 AM.png)

##### **Will PressForward work with my theme?**

> Yes, content aggregated by PressForward and selected for publication first becomes a "draft post" in your WordPress Dashboard. At this stage, you can reformat and publish the content just as you would any other blog post on your site.

##### **Can I change the way the item looks on my site?**

> Yes. You retain control of which posts are sent to draft in the **Posts** panel, and once there, you can format the post like you would any other WordPress post. A link to the original site of publication is automatically included at the bottom of each draft post to provide attribution for the content republished on your site.

##### **Am I allowed to republish content created by other people?**

> PressForward enables and encourages responsible use of aggregated content. This includes, for example, linking back to the original work, republishing selective quotes rather than a full article, and securing author permission for the reproduction of an entire post.
> 
> PressForward offers the option to [auto-redirect](user-manual/preferences.html#module-control) back to the original source. PressForward also retains [detailed metadata](https://github.com/PressForward/pressforward/wiki/Meta-fields) about each aggregated post, which can be revealed on your website by displaying [Custom Fields](http://codex.wordpress.org/Custom_Fields).

##### **How can I attribute content to the original author and source?**

> The original author and source of all aggregated content is retained and visible at each stage within PressForward. A link to the original site of publication is available at the bottom of each draft post. You also can turn on the [auto-redirect setting](user-manual/preferences.html#module-control). The original author’s name will appear with a republished post if you use WordPress default themes such as [Twenty Fourteen](http://wordpress.org/themes/twentyfourteen), or you can make your own site display additional information by revealing [Custom Fields](http://codex.wordpress.org/Custom_Fields).

##### **Can you point me to some publications that use PressForward?**

> Yes. [_Digital Humanities Now_](http://digitalhumanitiesnow.org/) and [_dh+lib_](http://acrl.ala.org/dh/) both use PressForward to power their collaboratively edited publications.

##### **Will PressForward work on a multisite or network site?**

> Yes; however, the multisite administrator must activate the PressForward plugin from the multisite plugin administration panel first in order to make it available to sub-site administrators and users. Each individual sub-site on a multisite can then decide whether or not to activate the plugin.

##### **How often does PressForward refresh and check for more sources?**

> Every thirty minutes, PressForward pulls in new items from your feeds.

##### **Why isn't my site retrieving content from a feed?**

> Watch for alerted feeds, the number of which will appear next to **Subscribed Feeds** in the PressForward menu. If you have alerted feeds, go to **Subscribed Feeds** and click **Alerts** at the top. In many cases, either the feed or the entire website has moved. If this is the case, find the site’s new feed or web address and follow the instructions [here](user-manual/subscribe-to-rssatom-feeds.html) to subscribe to the new RSS/Atom feed. Another reason could be that the there is no RSS feed for that particular website. If this is the case, PressForward cannot capture the website’s content, making the [Nominate This bookmarklet](user-manual/installing-and-using-the-nominate-this-bookmarklet.html#using-the-bookmarklet) your best option for republishing content from that site. There may be other reasons that the feed is invalid. Your first step should be to delete and re-subscribe to the problem feed. If you still cannot resolve an alerted feed, ask for help on the [support forum in the WordPress directory](http://wordpress.org/support/plugin/pressforward). You might find that PressForward is not retrieving content from a website but the feed isn’t showing up as an alerted feed. One reason could be that the site has not been recently updated with new content. It is also possible that the website has moved to a new address but the old site is still being maintained. In that case, find the site’s new web address and follow the instructions [here](user-manual/subscribe-to-rssatom-feeds.html) to subscribe to the new RSS/Atom feed.

##### **Why do I see short excerpts from some articles and the full content of others?**

> This originates with the feed you’ve added, rather than with PressForward. Some feeds choose only to syndicate excerpts, rather than the full article.

##### **Where can I find more extensive documentation?**

> The [PressForward repository on GitHub](https://github.com/PressForward/pressforward) and [PressForward’s own site](http://pressforward.org/) both include more extensive information about the plugin and its development.

##### **Who built PressForward?**

> PressForward is maintained by [Digital Scholar](https://digitalscholar.org/). It was originally developed by the [Roy Rosenzweig Center for History and New Media](https://rrchnm.org/) as part of a larger effort to develop tools and methods to facilitate the aggregation, curation, and redistribution of scholarship on the open web. PressForward was funded by the Alfred P. Sloan foundation. Our developers include [Aram Zucker-Scharff](http://aramzs.me/) and [Boone B. Gorges](http://boone.gorg.es/).

##### **I’ve got a question not listed here. How can I get an answer?**

> The PressForward team will monitor and respond to questions posted on the [support forum in the WordPress directory](http://wordpress.org/support/plugin/pressforward). Ask! We’re happy to help.