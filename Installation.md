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

# Install ExifTool
If you want to use the `sync-exif2db` script to sync ratings from EXIF into the MediaLibrary database and vice versa, you need to install a ExifTool. Instructions can be found [here from Mirko Weber](http://mirkoweber.blogspot.nl/2013/06/fixing-exif-data-on-qnap-nas.html)

For your convenience also find the steps below:

````
ipkg update
ipkg install perl
ipkg install make
cd /opt
wget  http://www.sno.phy.queensu.ca/~phil/exiftool/Image-ExifTool-9.32.tar.gz
tar zxvf Image-ExifTool-9.32.tar.gz
cd Image-ExifTool-9.32.tar.gz
perl Makefile.PL
make test
make install
cd /opt
ipkg install libjpeg
````