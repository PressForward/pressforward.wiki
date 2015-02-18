_The PressForward Plugin is a tool for aggregating and curating content from the web from within the WordPress dashboard. PressForward is designed to support bloggers and editorial teams who wish to aggregate and share content from a variety of sources._

_PressForward provides a feed reader within the WordPress dashboard, a tool for collaborative editorial work, and a process for republishing aggregated content._

You may also wish to view the [Quick Start Guide](Quick-Start-Guide) 

* [Installing PressForward](https://github.com/PressForward/pressforward/wiki/User-Manual#installing-pressforward)
* [Aggregating Content](https://github.com/PressForward/pressforward/wiki/User-Manual#aggregating-content)
* [Reading, Discussing, and Curating Content](https://github.com/PressForward/pressforward/wiki/User-Manual#reading-discussing-and-curating-content)
* [Folders](https://github.com/PressForward/pressforward/wiki/User-Manual#folders)
* [Preferences](https://github.com/PressForward/pressforward/wiki/User-Manual#preferences)

##Installing PressForward

[View the PressForward Installation Screencast](http://pressforward.org/the-pressforward-plugin/screencasts/)

_To install from the WordPress Administrative Dashboard:_

1. Select the **Add New** tab from the **Plugins** menu
1. Search for PressForward
1. Click **Install Now**

_To install via FTP:_

1. Go to [http://wordpress.org/plugins/pressforward/](http://wordpress.org/plugins/pressforward/).
1. Download the most recent version.
1. Rename the unzipped folder ‘pressforward.’
1. Place the ‘pressforward’ folder in your ‘/wp-content/plugins’ directory through your FTP client.
1. Activate plugin via the “Installed Plugins” menu in WordPress Dashboard.
1. The installed plugin should now appear in your toolbar on your Wordpress Dashboard. Clicking on the item will provide a dropdown menu. (Note: a collapsed toolbar will appear differently on your page. Please see the screenshots below.)Take a moment to click through each of the PressForward tabs and familiarize yourself with the structure of the plugin.

![Press Forward Menus](https://raw.githubusercontent.com/PressForward/images/wiki/menus.png)

##Aggregating Content
###Subscribe to RSS/Atom Feeds
_The feeds you add will populate the “All Content” panel and your feed subscriptions will appear in the “Subscribed Feeds” panel. If this is your first time using feeds, please visit the tutorial available [here](http://www.paulstamatiou.com/how-to-getting-started-with-rss/). There are two ways to add feeds. You can either add feeds one at a time or import them from another reader with an OPML file. Regardless, you should save a list of your feeds in a backup file outside of the plugin._ 

1. Select the **Add Feed** tab from the **PressForward** menu.
1. To add a single feed, just paste the complete URL (http://...) or RSS path into the “Add Single Feed” box.
1. To add a list of feeds, copy the link to the OPML file in the “Add OPML” box.
1. No HTTPS allowed
1. Link needs to be live http:// link, no local files
1. File does not necessarily have to exist, ie, you can use a dropbox-generated url.
1. Save Changes. 
1. Click on **Subscribed Feeds** to confirm that each feed has been uploaded. The syndicated content will begin to appear on the **All Content** page in 30 minutes.

![Subscribe to Feeds](https://raw.githubusercontent.com/PressForward/images/wiki/Subscribe%20to%20Feeds.png)

###Collect Content from the Web using the “Nominate This” Bookmarklet

Any content from the web can be collected using the **Nominate This** bookmarklet.

####Installing the Bookmarklet####

1. Select the **Tools** tab from the **PressForward** menu in the left toolbar.
1. The bookmarklet is installed by adding it to your browser's bookmark bar. You’ll want to ensure you have the bookmark bar visible in your browser when installing the bookmarklet. 
1. To complete the installation, drag and drop the **Nominate This** bookmarklet into your browser’s Bookmark Bar.

![PressForward Installer](https://raw.githubusercontent.com/PressForward/images/wiki/Nominate%20This%20Installer.png)

####Using the Bookmarklet####

1. Open the blog post or article you would like to select on its own individual page. 
1. Press the **Nominate This** bookmarklet in your Bookmark Bar. A popup window will appear and the content from the current page will populate the title and content fields. 
_(You will be prompted to log in if you are not already logged in.)_
1. Ensure that all the information you would like to display in the nomination is displayed in the fields. 
1. Enter the **Author(s)** in the box provided if you wish to include that metadata.
1. Add any Categories or Tags that you wish to at this stage.
1. Click the **Nominate** button on the top right of the popup window. After the nomination has been processed, the window will then appear blank. Nominated items will appear in the **Nominated** tab. 

Notes: If you have appropriate user privileges, you will see a “send to draft” button. Any items sent to draft will appear as a draft post under **Posts**.

![Nominate This Popup](https://raw.githubusercontent.com/PressForward/images/wiki/Nominate%20This%20Popup.png)

##Reading, Discussing, and Curating Content
###How to Read, Add Comments, and Nominate Items

[View the Reading and Nominating Content Screencast](http://pressforward.org/the-pressforward-plugin/screencasts/)

_The **All Content** panel is populated from your subscribed feeds. Items from the **Nominate This** bookmarklet can be found in **Nominated**. In both the **All Content** and **Nominated** panels users have the option of viewing items in several ways, outlined below. Users may also select **Full Screen** mode by selecting that option on the top of the page. In **All Content** the user may also **Refresh** the feeds._

1. Select the **All Content** tab from the **PressForward** menu.
1. From **All Content** you can browse items by seeing the title, author, and the first 75 characters of each post. As you scroll down the page, additional items will load. You also can **sort by item date** or **sort by date entered feed**, and quickly show only **my starred items** or **my nominations**.
1. There are two modes to browse items:
	+ The default browse view is the **Grid** “snippet” view.	
	![All Content Grid View](https://raw.githubusercontent.com/PressForward/images/wiki/All%20Content%20Grid.png)	
	+ You can also switch to a **List** layout. 
	![All Content List View](https://raw.githubusercontent.com/PressForward/images/wiki/All%20Content%20List.png)
1. To read a full item, click on the title. This will launch the **Reader View**. From here you can navigate between articles, **Add a Comment**, star items, and nominate items for publication. If you want to go back to the **All Content** view, click the "X" in the top right corner or the "close" button in the bottom right corner. To move to the Previous or Next item within that feed, click on the titles.
	
	![Reading View All Content](https://raw.githubusercontent.com/PressForward/images/wiki/Reading%20View.png)
	
* The toolbar that appears with each individual post enables you to interact with each item and to select particular items for publication.<br>
![All Content Tool Bar](https://raw.githubusercontent.com/PressForward/images/wiki/All-Content-toolbar-annotated.png)<br>
From left to right:
	* The "i"  reveals more detailed information about the item, such as the original URL, the date published, the author, and assigned tags.
	* The star is a user-specific feature that enables you to mark particular items that you would like to return to or find interesting.
	* The conversation box refers to the number of comments that have been made on the post.
	* Select the single arrow to nominate the item for editorial review. Nominated items will appear under the **Nominated** section.
	* Select "close" to exit the full post view.



###How to Review, Select, and Publish Nominations

[View the Reviewing, Selecting, and Publishing Nominations Screencast](http://pressforward.org/the-pressforward-plugin/screencasts/)

1. Select the **Nominated** tab.
![Nominated](https://raw.githubusercontent.com/PressForward/images/wiki/Under%20Review.png)
1. Extended content of all the nominated items will appear in a list view. 
1. Nominated items can be sorted by **item date**, by **date nominated**, or by **number of nominations** via buttons on top left.
a. Users can also decide whether to **Show Archived** items or **Hide** them by toggling the orange button.
1. Each item has a similar icon bar to the **All Content** with three variations:
<br>![Nominated Tool Bar](https://raw.githubusercontent.com/PressForward/images/wiki/Under-Review-menu%20annotated.png)<br>
	+ The icon next to the comment counter indicates the number of nominations. 
	+ The icon next to the nomination counter archives the nomination.
	+ The double arrow icon sends the full content and metadata of the post into the regular WordPress dashboard as a draft post. The button will turn **Green** when the content is sent to draft.
	+ Nominated posts remain visible in **Nominated** until Archived.
1. To read the full item, click on the title. This will launch the **Reader View**. From here you can navigate between articles, read or **Add a Comment**, star items to return to later, and send items to draft for publication. If you want to go back to the “snippet” view, use the "X" in the top right corner or the "close" button in the bottom right corner.
1. After all the items have been sent to draft that you wish to publish, switch to the WordPress **Posts** panel to view them.
1. Check each post to ensure that it is formatted how you wish.
1. Publish as you would any other Wordpress post.

##Folders

_Feeds can be organized into folders and items in **All Content** can be filtered by folder._ 

###Add New Folders: 
1. Select the **Folders** tab from the **PressForward** menu in the left toolbar.
1. Underneath **Add a New Folder** enter a name for the folder.  You can also enter a slug, a parent folder if desired, and a description.  
1. When finished, click the **Add New Folder** button.
1. The new folder will appear in the list on the right. 

###Add Feeds to Folders: 
1. Select the **Subscribed Feeds** tab from the **PressForward** menu in the left toolbar. 
1. Hovering over any feed will bring up a menu of actions that can be applied to the feed.
1. Select **Quick Edit**
1. Under **Folders** select the folders that the feed should belong to.  

###Filter Content by Folders: 
1. Select the **All Content** tab from the **PressForward** menu in the left toolbar.
1. On the right side of the screen select the **Folders** button.
1. A hierarchical list of folders and their associated feeds will appear.  Select any folder to filter the content. 
1. Select the blue **Show All** button to un-filter the content.

##Preferences
###User Options
1. **Infinite Scroll Active** - Turns infinite scroll on or off. 
1. **Show side menu** - Turns the 'Menu' option on in both All Content and Under Review.  The 'Menu' panel displays feed alerts.
1. **Number of feed items per page** - Default is 20. 
2. 
###Site Options
###User Control
###Module Control

###Site Options
1. **Seconds to redirect user to source** - Enable site viewers’ automatic redirect to posts’ original content. 0 means no direct.
1. **Advanced User Role Management** - May be required if you customize the user roles or capabilities within Wordpress.
1. **Show item author as source** - this is on by default. 
1. **Turn Alerts on or off** - default is on. 
1. **Months to retain feed items** -- default is 2.
1. **Number of errors before a feed is marked as malfunctioning** -- default is 50.

###User Control
_The PressForward plugin allows for multiple users to add, nominate and post content. For a list and description of Wordpress User Roles see the Wordpress Codex article. Modify these settings under **Preferences** and **User Control**. These settings can be modified at any time._

1. **PressForward Menu Group** - users can see the plugin in the WordPress dashboard
1. **All Content Menu** - users can see all the content from feeds and nominate items
1. **Nominated Menu** - users can see all the nominated items and send them to draft
1. **Non-User Preferences Tabs** - users can access and alter Preferences
1. **Feeder Menu** - users can add feeds
1. **Internal Commenting Feature** - users can use the commenting function
1. **Debugging Log** - users can access the **View Log** menu to view the feed retrieval log  

###Module Control
1. **Internal Commenting** - This module provides allows users to comment on posts through the editorial process.
1. **Debugger Log Viewing Module** - This module provides a way to view the feed retrieval log within the dashboard.
1. **Foo Test Module** - This module provides a set of test functions for developers to check. 
1. **rss-import Module** - keep at **Yes**
1. **RSS Output Module** - This module provides a way to output RSS Feeds from your subscribed items. An RSS Feed consisting of all your subscribed items will be available at your domain "/feedforward."