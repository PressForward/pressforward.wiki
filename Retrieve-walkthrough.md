Function order:
* Call `step_through_feedlist`
* Retrieve feedlist using `pf_feedlist`
* Get `feeds_iteration` option to determine position.
* Check if option indicates we are go to retrieve `feeds_go_switch`
* Check what the last iteration was from option `prev_iteration`
* Insure current iteration count is one greater than the last count.
* Check that we are past the last feed.
* Get the feed data from the feedlist by taking what is stored in the `feeds_iteration` as the position of the array.
* Check that the system has properly notified other actors that we have inside the overall iteration with the `iterate_going_switch`
* Check if we are on the last key.
* If we are, we'll need to reset the retrieval process and set the `iterate_going_switch` to zero, so no further iteration occurs. We'll also be setting the feed position back to zero.
* 