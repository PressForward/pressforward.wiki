### How to Install the Plugin
1. Go to [https://github.com/PressForward/pressforward/tags](https://github.com/PressForward/pressforward/tags)
1. Download the zip or tar.gz file of the most recent version
1. Rename zipped folder 'pressforward'
1. Place the 'pressforward' folder in the '/wp-content/plugin' directory
1. Activate plugin via the **Installed Plugins** menu in the Wordpress Dashboard

### How to Add Feeds
_You can either add feeds one at a time or import them from another reader with an OPML file_

1. Select the **Feeder** menu from the **PressForward** tab in the Wordpress Dashboard
1. To add a single feed just past the complete URL (http://...) or RSS path into the "Add Single Feed" box
1. To add a list of feeds copy the link to the OPML file into the "Add OPML" box
   + No HTTPS allowed
   + Link Needs to be live http:// link, no local files
   + File does not necessarily have to exist, ie you can use a dropbox-generated url
1. Save Changes

_**When installing 2.3 or 2.4 be sure to click "Switch Feeds to new retrieval setup." Note: you only need to do this one time after updating to 2.3 or 2.4**_

### Preferences
_Select the **Preferences** menu from the **PressForward** tab in the Wordpress Dashboard_

#### _Modules_

1. **ab-subscribe Module** - keep at **Yes**
1. **Internal Commenting** - Administrators can disable the internal commenting feature
1. **Debugger Log Viewing Module** - Enables “Log View” menu to view feed retrieval log
1. **Foo Test Module** - keep at **Yes**
1. **rss-import Module** - keep at **Yes**
1. **Redirect Box** - Enable site viewers’ automatic redirect to posts’ original content

#### _User Control_

_For a list and description of Wordpress User Roles see the [Wordpress Codex article](http://codex.wordpress.org/Roles_and_Capabilities)_

1. **PressForward Menu Group** - users can see the plugin in the left toolbar
1. **All Content Menu** - users can see all the content from feeds and nominate items
1. **Under Review Menu** - users can see all the nominated items and send them to draft
1. **Preferences Menu** - users can access and alter Preferences
1. **Feeder Menu** - users can add feeds
1. **Internal Commenting Menu** - this menu is currently under development but will contain options for controlling the commenting features of the plugin
1. **Internal Commenting Feature** - users can use the commenting function
1. **Debugging Log** - users can access the **View Log** menu to view the feed retrieval log  

### How to Read and Nominate Content
In both **All Content** and **Under Review** sections users have the option of viewing them in **Full Screen** mode by selecting that option on the top of the page. In **All Content** the user also has the option to **Refresh** the feeds and update the content.

1. Select the **All Content** menu from the **PressForward** tab in the Wordpress Dashboard
1. There are two main ways to read the items in the Reader:
   + The default view is the **Grid** “snippet” view, where you can see the title, author, and the first 100 characters of each post. As you scroll down the page, additional items will load. You can also switch to the **List** layout, similar to what existed in Google Reader, by selecting **List** from the horizontal navigation above the feed items. 
![All Content](https://lh4.googleusercontent.com/PGDTssV3dqPCpP9H3weO2xCnXY6PiVM2lUEH5nz80cfAP3oJ-s3QDSz-1ZubXie2BS7fmFP1OSrd2HHRNAlPQ2R79PhHrftqsX6pOKtV52jQnjPMeP0qXcuoiQ)
   + To read the full item, click on the title. This will launch the reading view. From here you can navigate between articles, add a comment, star items to return to later, and nominate items for publication. If you want to go back to the “snippet” view, use the "X" in the top right corner or the "close" button in the bottom right corner.
![Full Article Text](https://lh5.googleusercontent.com/2WbnVX04dZVFxLt48zX_HqMeZw1Q9yLr6sJa6ZyvjAzvi9JdmS6MYoWXqgpMdKD2tvygvoXYMPnmYl2ikn2VG7u4KaghpYOZw1Wsb9RTudCy3tA6k1tFPPkBtQ)

The bar that appears with each individual post enables you to interact with each item and to select particular items for publication.
![Toolbar](https://lh5.googleusercontent.com/ulWIAzQf9KpsweJohTciufkLEGWZgfQ4q17NpoOjO35AwLQYn05a3gsTz4ARRDZ0dqpfs4h11-vp9VmIQlHqXnMO1Z1zvHyne1hsZkZBEtWMPDK6GLziBKxd9Q)

From left to right:
+ The **"i"**  reveals more detailed information about the item, such as the original URL, the date published, the author, and assigned tags.
+ The **Star** is a user-specific feature that enables you to mark particular items that you would like to return to or find interesting, but have not determined if worthy of nomination.
+ The **Conversation** box refers to the number of comments that have been made on the post.
+ Select the **Double Arrow** to nominate the piece for editorial review
+ Select **Close** to exit the full post view.

### How to Use the "Nominate This" Bookmarklet
In addition to nominating items in the feed via the double arrow button for each post, users can nominate content that is not accessible via RSS feeds using the **Nominate This** bookmarklet

#### _Installing the Bookmarklet_

1. Select the **All Content** menu from the **PressForward** tab in the Wordpress Dashboard
   + The bookmarklet is also available via the **Feeder** menu but access to this menu requires a specific user permission level
1. Select the **Menu** button in the top right of the page
1. Drag the **Nominate This** bookmarklet to your browser’s Bookmark Bar

#### _Using the Bookmarklet_

1. With your browser open to the page you wish to nominate, press the **Nominate This** bookmarklet in your Bookmark Bar
1. A popup window will appear with the Title and Content filled from the content open in your browser. 
   + You will be prompted to log in if you are not already
1. Ensure that all the information is displayed that you want to include in the nomination
1. Enter the **Author(s)** in the box provided if you wish to include that metadata
1. Add any Categories or Tags that you wish to at this stage
1. Select the **Nominate** or **Send to Draft** button on the top right of the popup window
   + _Currently, all buttons send the content as a nomination to the Under Review section of the plugin. Being able to send a nomination directly to draft is under development._
![Nominate This Popup Window](https://lh5.googleusercontent.com/VyhhWpzXterwBLpPWbqd7-DUb4ONMxwYQrknVpzAg-fHdxHrQ496IYhQd55CxK7vWM5oyoA6ta53xVn_VFnHMmGTu8Rr2tMNiNzHWAaOGXOuc_dlYGzMk-v1mA)

### How to Review and Publish Nominations

1. Select the **Under Review** menu from the **PressForward** tab in the Wordpress Dashboard
1. Extended content of all the nominated items will appear in a list view
![Under Review](https://lh6.googleusercontent.com/Jw3smeVE0Six0WBHK0v8oYAsabLuvYrr2NNDYIwb5VIoQwJ-xCPT44c25g-nMjVgogXck85-kCDCfg5fcO7jk5taxZM_rTThFI62XfngqhoF4GEzlYArUbogDQ)
1. Nominated items can be sorted by item date or by date nominated via buttons on top left
   + Users can also decide whether to **Show Archived** items or **Hide** them
1. To read the full item, click on the title. This will launch the reading view. From here you can navigate between articles, add a comment, star items to return to later, and nominate items for publication. If you want to go back to the “snippet” view, use the "X" in the top right corner or the "close" button in the bottom right corner.
1. Each item has a similar icon bar to the **All Content** with two variations
![Second Toolbar](https://lh5.googleusercontent.com/R_eZuFWBaEZ_3aJ6U3MHVLxUvEBoVyTbLdZEXz5cM25iW30TR0e1eacvuUJ9a34b7XXD2ZAwe-aRr343MxsKlWfACIuuc-lZiIjFaP4gcGlxytZosPvuHgHpOg)
   + The icon next to the comment counter **Archives** the nomination
   + The **Double Arrow** sends the full content and metadata of the post into the regular WordPress dashboard as a draft post. The button will turn green 
   + Nominated posts remain visible in Under Review until **Archived**

1. After all the items have been sent to draft that you wish to publish, switch to the normal Wordpress **Posts** view to see them
1. Check each post to ensure that it is formatted how you wish
1. Publish like you would a standard Wordpress post