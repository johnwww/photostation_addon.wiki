# Configure QNAP QTS
- Enable WebServer incl WebDAV (Control Panel -> Web Server)
- Enable WebDAV incl guest access on folders with Photos & Thumbnails (Control Panel -> Shared Folders, Action -> Edit Shared Folder Permission option, Select permission type drop down -> WebDAV access, at the bottom tick checkbox 'Allow guests to have read access to this network share')
- Verify that you can see & access the shared folders & photos via a browser

# Install add on
- Copy all files & folders from this add-on into the Web folder of your NAS
- Update the MediaLibrary database name in the header of the `medialibrary_api.php` file