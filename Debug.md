Put into wp-config.php for your site the following line:

`define( 'PF_DEBUG', true );`

You will also need to go into the base of your uploads directory at `wp-includes/uploads` and create the logfile with the name. `pressforward.log`. 

The file should be in the uploads directory, but not in the year or month folders. 

Depending on your server's configuration you may also need to change the permissions on that file to make it accessible to WordPress.