# All-in-One WP Migration
[By ServMask](https://servmask.com/)

[Plugin Documentation](https://wordpress.org/plugins/all-in-one-wp-migration/)

This plugin is used when migrating WordPress databases and `/wp-content/uploads/` - Media Library - between environments.  

In addition, it can also be utilized as a simple backup tool to archive additional items such as:
* Plugins
* MU-Plugins
* Themes

## Quickstart Guide
1. Install plugin
2. Activate plugin
3. Import / Export a `.wpress` file

## Exporting
When exporting the most important step is determining which items need to exported and which items should be excluded.  This is determined by which items are managed in the repository and which are not.

For most sites the following are managed in git:
* Themes
* Plugins
* MU-Plugins

This means when Exporting you should expand the **Advanced options** panel and check the boxes of items to _Exclude_ from the Export.

Once Advanced options are selected click **Export To** and select **File** to generate a `.wpress` file.

### Example Export Selection
![](https://res.cloudinary.com/rebuild-group/image/upload/v1530584405/Rebuild%20Group/ai1m-export-db_media.png)
This configuration is best when you want to import in the Media Library and the Database.

### Alternate Export Configuration
![](https://res.cloudinary.com/rebuild-group/image/upload/v1530584406/Rebuild%20Group/ai1m-export-db_only.png)
This configuration is best when you don't need to import in a complete Media Library.

## Importing
Importing files are as simple as going to the Plugin Import page in the WP Dashboard and dragging in the exported `.wpress` file.  Navigate the dialog confirmation boxes and upon sucessful import it will prompt you to re-save the WordPress Permalinks.  This may not always be necessary, although it doesn't hurt.
