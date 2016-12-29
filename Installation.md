# Configure QNAP QTS
- Enable WebServer incl WebDAV (Control Panel -> Web Server)
- Enable WebDAV incl guest access on folders with Photos & Thumbnails (Control Panel -> Shared Folders, Action -> Edit Shared Folder Permission option, Select permission type drop down -> WebDAV access, at the bottom tick checkbox 'Allow guests to have read access to this network share')
- Verify that you can see & access the shared folders & photos via a browser

# Backup MediaLibrary & Photos
The add-on is under active development & has functionally to change the MediaLibrary database & write EXIF data into your photos. As there can be bugs in the software that could corrupt your files you need to make sure you make a backup of your photos and MediaLibrary before installing the add-on.

To backup your photos you can use standard backup functionality provided by QTS (RAID is not enough, make sure you have an offline backup as well). 

For the MediaLibrary database that contains all metadata you need to manually make a backup. You can find an instruction on the [[MediaLibrary database]] page

# Install add on
- Copy all files & folders from this add-on into the Web folder of your NAS
- Update the MediaLibrary database name in the header of the `medialibrary_api.php` file