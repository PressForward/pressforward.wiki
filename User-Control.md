The following options are used internally for setting user control.

* `pf_menu_group_access` - Overall access of the PressForward menu group in WordPress
 + Default: _edit_posts_
* `pf_menu_all_content_access` - Access to the All Content menu page.
* * Default: _edit_posts_
* `pf_menu_under_review_access` - Access to the Under Review menu page.
 + Default: _edit_posts_
* `pf_menu_preferences_access` - Access to the Preferences page. 
 + Default: _edit_posts_
* `pf_menu_feeder_access` - Access to the Feeder menu page. 
 + Default: _edit_others_posts_
* `pf_menu_add_nomination_access` - Access to the  Add Nomination menu page. 
 + Default: _edit_posts_

From: `admin.php ln 38`

In constructing future user control options note the structure:
`pf_access[ [feature type]_[feature name] ]`