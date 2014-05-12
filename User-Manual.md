_The PressForward Plugin is a tool for aggregating and curating content from the web from within the WordPress dashboard. It is designed to support bloggers and editorial teams who wish to aggregate and share content from a variety of sources._

_The plugin provides an feed reader within the WordPress dashboard, a tool for collaborative editorial work, and a process for republishing aggregated content. Users should post questions and feedback to our Google Group:  https://groups.google.com/forum/?fromgroups#!forum/pressforward-dev._


### How to Install
1. Go to [https://github.com/PressForward/pressforward/tags](https://github.com/PressForward/pressforward/tags)
1. Download the zip or tar.gz file of the most recent version
1. Rename zipped folder 'pressforward'
1. Place the ‘pressforward’ folder in your ‘/wp-content/plugins’ directory in your **FTP client**.
1. Activate plugin via the **Installed Plugins** menu in the Wordpress Dashboard
1. The installed plug-in should now appear in your toolbar on your Wordpress Dashboard. Clicking on the item will provide a dropdown menu. (note: a collapsed toolbar will appear differently on your page.) Take a moment to click through each of the PressForward menus and familiarize yourself with the structure of the plugin.


### How to Add Feeds
_The feeds you add will populate content on the “All Content” page and a list of the feeds to which you have subscribed will appear on the “Subscribed Feeds” page. If this is your first time using feeds, please visit the tutorial available [here](http://www.paulstamatiou.com/how-to-getting-started-with-rss/). There are two ways to add feeds. You can either add feeds one at a time or import them from another reader with an OPML file._

1. Select the **Feeder** panel from the **PressForward** menu in the Wordpress Dashboard
1. To add a single feed just past the complete URL (http://...) or RSS path into the "Add Single Feed" box
1. To add a list of feeds copy the link to the OPML file into the "Add OPML" box
   + No HTTPS allowed
   + Link Needs to be live http:// link, no local files
   + File does not necessarily have to exist, ie you can use a dropbox-generated url
1. Save Options
1. You will see a confirmation dialog box that confirms the addition of the feed.
1. If you are upgrading from any version lower than 2.2 to any version higher than 2.3, you will need to click the _**Switch feeds to new retrieval setup**_ button.  This only needs to be done once at the time of the upgrade. If you are installing any version higher than 2.3 for the first time, or upgrading from 2.3 to any higher version, you do not need to click this button.
1. The **Subscribed Feeds** menu will list all of the feed subscriptions. The posts sent via the feeds will appear on the **All Content** page.


### Preferences
_The PressForward plug-in requires several settings in order to function appropriately. Select the **Preferences** panel from the **PressForward** menu in the left toolbar and set the following preferences:_

#### _Modules_

1. **ab-subscribe Module** - keep at **Yes**
1. **Internal Commenting** - Administrators can disable the internal commenting feature
1. **Debugger Log Viewing Module** - Enables “Log View” menu to view feed retrieval log
1. **Foo Test Module** - keep at **Yes**
1. **rss-import Module** - keep at **Yes**
1. **RSS Output Module** - provides a way to create an RSS feed that combines all your subscriptions. Feed will be available at your domain "/feedforward."
1. **Redirect Box** - Enable site viewers’ automatic redirect to posts’ original content after a number of seconds (eg, 0= no redirect; 5 = 5 seconds)

#### _User Control_
_The PressForward plug-in allows for multiple users to add, nominate and post content. For a list and description of Wordpress User Roles see the [Wordpress Codex article](http://codex.wordpress.org/Roles_and_Capabilities). Modify these settings under **Preferences** and **User Control**. These settings can be modified at any time._

1. **PressForward Menu Group** - users can see the plugin in the left toolbar
1. **All Content Menu** - users can see all the content from feeds and nominate items
1. **Under Review Menu** - users can see all the nominated items and send them to draft
1. **Preferences Menu** - users can access and alter Preferences
1. **Feeder Menu** - users can add feeds
1. **Internal Commenting Menu** - this menu is currently under development but will contain options for controlling the commenting features of the plugin
1. **Internal Commenting Feature** - users can use the commenting function
1. **Debugging Log** - users can access the **View Log** menu to view the feed retrieval log  

### How to Read and Nominate Content
_Familiarize yourself with the organization of the content pages. Content items are populated from your subscribed feeds. (You can view a list of your feeds under **Subscribed Feeds** and add more feeds in **Feeder**.)  In both **All Content** and **Under Review** panel users have the option of viewing items in several ways, outlined below. Users may also select **Full Screen** mode by selecting that option on the top of the page. In **All Content** the user may also **Refresh** to update the content._

1. Select the **All Content** panel from the **PressForward** menu in the left toolbar
1. There are two main ways to read the items in **All Content**:
   + The default view is the **Grid** “snippet” view, where you can see the title, author, and the first 100 characters of each post. As you scroll down the page, additional items will load. You can also switch to the **List** layout, similar to what existed in Google Reader, by selecting **List** from the horizontal navigation above the feed items. 
![All Content](https://lh4.googleusercontent.com/PGDTssV3dqPCpP9H3weO2xCnXY6PiVM2lUEH5nz80cfAP3oJ-s3QDSz-1ZubXie2BS7fmFP1OSrd2HHRNAlPQ2R79PhHrftqsX6pOKtV52jQnjPMeP0qXcuoiQ)
   + To read the full item, click on the title. This will launch the reading view. From here you can navigate between articles, click "respond to this post" in order to add a comment, star items to return to later, and nominate items for publication. If you want to go back to the “snippet” view, use the "X" in the top right corner or the "close" button in the bottom right corner. To move to the Previous or Next item click on the titles.
![Full Article Text](https://lh5.googleusercontent.com/2WbnVX04dZVFxLt48zX_HqMeZw1Q9yLr6sJa6ZyvjAzvi9JdmS6MYoWXqgpMdKD2tvygvoXYMPnmYl2ikn2VG7u4KaghpYOZw1Wsb9RTudCy3tA6k1tFPPkBtQ)

The bar that appears with each individual post enables you to interact with each item and to select particular items for publication.
![Toolbar](https://lh5.googleusercontent.com/ulWIAzQf9KpsweJohTciufkLEGWZgfQ4q17NpoOjO35AwLQYn05a3gsTz4ARRDZ0dqpfs4h11-vp9VmIQlHqXnMO1Z1zvHyne1hsZkZBEtWMPDK6GLziBKxd9Q)

From left to right:
+ The **"i"**  reveals more detailed information about the item, such as the original URL, the date published, the author, and assigned tags.
+ The **Star** is a user-specific feature that enables you to mark particular items that you would like to return to or find interesting, but have not determined if worthy of nomination.
+ The **Conversation** box refers to the number of comments that have been made on the post.
+ Select the **Double Arrow** to nominate the piece for editorial review. Nominated items will appear under the **Under Review** section.
+ Select **Close** to exit the full post view.

#### How to Use the "Nominate This" Bookmarklet
_In addition to nominating items in the feed via the double arrow button for each post, users can nominate any content from the web using the **Nominate This** bookmarklet._

##### _Installing the Bookmarklet_

1. Select the **All Content** panel from the **PressForward** menu in the left toolbar.
   + The bookmarklet is also available via the **Feeder** menu but access to this menu requires a specific user permission level.
1. Select the **Menu** button in the top right of the page.
1. Drag the **Nominate This** bookmarklet to your browser’s Bookmark Bar. You’ll want to ensure you have the Bookmark Bar visible in your browser when installing the bookmarklet.
1. To complete the installation, drag and drop the Nominate This bookmarklet into your browser’s Bookmark Bar.


##### _Using the Bookmarklet_

1. With your browser open to the page you wish to nominate, press the **Nominate This** bookmarklet in your Bookmark Bar.
1. A popup window will appear with the Title and Content filled from the content open in your browser. 
   + _You will be prompted to log in if you are not already_
1. Ensure that all the information is displayed that you want to include in the nomination.
1. Enter the **Author(s)** in the box provided if you wish to include that metadata.
1. Add any Categories or Tags that you wish to at this stage.
1. Select the **Nominate** or **Send to Draft** or **Submit for Review** button on the top right of the popup window.
   + _Currently, all buttons send the content as a nomination to the Under Review section of the plugin. Being able to send a nomination directly to draft is under development._
![Nominate This Popup Window](https://lh5.googleusercontent.com/VyhhWpzXterwBLpPWbqd7-DUb4ONMxwYQrknVpzAg-fHdxHrQ496IYhQd55CxK7vWM5oyoA6ta53xVn_VFnHMmGTu8Rr2tMNiNzHWAaOGXOuc_dlYGzMk-v1mA)

### How to Review and Publish Nominations

1. Select the **Under Review** panel from the **PressForward** menu in the left toolbar.
1. Extended content of all the nominated items will appear in a list view.
![Under Review](https://lh6.googleusercontent.com/Jw3smeVE0Six0WBHK0v8oYAsabLuvYrr2NNDYIwb5VIoQwJ-xCPT44c25g-nMjVgogXck85-kCDCfg5fcO7jk5taxZM_rTThFI62XfngqhoF4GEzlYArUbogDQ)
1. Nominated items can be sorted by item date or by date nominated via buttons on top left.
   + Users can also decide whether to **Show Archived** items or **Hide** them.
1. Each item has a similar icon bar to the **All Content** with two variations.
![Second Toolbar](https://lh5.googleusercontent.com/R_eZuFWBaEZ_3aJ6U3MHVLxUvEBoVyTbLdZEXz5cM25iW30TR0e1eacvuUJ9a34b7XXD2ZAwe-aRr343MxsKlWfACIuuc-lZiIjFaP4gcGlxytZosPvuHgHpOg)
   + The icon next to the comment counter archives the nomination.
   + The double arrow icon sends the full content and metadata of the post into the regular WordPress dashboard as a draft post. The button will turn green.
   + Nominated posts remain visible in **Under Review** until archived.
1. To read the full item, click on the title. This will launch the reading view. From here you can navigate between articles, add a comment, star items to return to later, and send items to draft for publication. If you want to go back to the “snippet” view, use the "X" in the top right corner or the "close" button in the bottom right corner.
1. After all the items have been sent to draft that you wish to publish, switch to the **Posts** menu in the WordPress toolbar to view them.
1. Addtional metadata related to each post is visible if you enable the "Custom Fields," available from the "Screen Options" in the top right corner.
1. Check each post to ensure that it is formatted how you wish.
1. Publish like you would a standard WordPress post.