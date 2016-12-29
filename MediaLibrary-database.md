# Database
There currently is very limited functionally available in the QTS web interface to maintain the MediaLibrary. For below actions you therefore need to use the shell for example by connecting to your NAS via SSH.

The data of the MediaLibrary is stored in a MariaDB instance. Main files can be found under `/usr/local/mysql/`. this also includes a `mysql` executable that can be used for running manual & batch queries.

Note that the shell scripts use the `mysql` executable for interacting with the database, while the web pages rely on standard PHP libraries to connect to the database.

# Backup
Making a backup of the MediaLibrary database can be done via the following command:

    /usr/local/mysql/bin/mysqldump --defaults-file=/usr/local/mysql/my-mariadb.cnf -u <user> -p<password> <database> > <backup file>

- User: root
- Password: qnapqnap
- Database: s0n (n starts at 0 and is incremented by 1 every time you rebuild the database via the QNAP control panel)
- Backup file: filename of backup file

Example:

    /usr/local/mysql/bin/mysqldump --defaults-file=/usr/local/mysql/my-mariadb.cnf -u root -pqnapqnap s01 > backup_s01_20161229.sql

# Restore
Restoring a backup goes in a similar way:

    /usr/local/mysql/bin/mysql --defaults-file=/usr/local/mysql/my-mariadb.cnf -u <user> -p<password> -D<database> < <backup file>

# Database tables
For a dump of all database tables (without data) run the following command:

    /usr/local/mysql/bin/mysqldump --defaults-file=/usr/local/mysql/my-mariadb.cnf --no-data -u root -pqnapqnap s01 > medialibrary-structure.sql

Find the main tables being used for the addons below.

## dirTable
Table that contains the main folders & full paths that are included in the MediaLibrary
````
CREATE TABLE `dirTable` (
  `iDirId` bigint(20) NOT NULL AUTO_INCREMENT,
  `cDirName` varchar(511) CHARACTER SET utf8 DEFAULT NULL,
  `iParentDirId` bigint(20) DEFAULT NULL,
  `cFullPath` varchar(1023) CHARACTER SET utf8 DEFAULT NULL,
  `ProtectionStatus` bigint(20) DEFAULT NULL,
  `ProtectionStatus2` bigint(20) DEFAULT NULL,
  `DateCreated` bigint(20) DEFAULT NULL,
  `DateModified` bigint(20) DEFAULT NULL,
  `iFileSize` bigint(20) DEFAULT NULL,
  `iStorageId` int(11) DEFAULT NULL,
  `InvalidFlag` int(11) NOT NULL DEFAULT '0',
  `AttrFlag` int(11) NOT NULL DEFAULT '0',
  `LastUpdate` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `QtagId` char(64) DEFAULT NULL,
  PRIMARY KEY (`iDirId`),
  KEY `idx_LastUpdate` (`LastUpdate`),
  KEY `dir_iParentDirId` (`iParentDirId`),
  KEY `dir_cDirName` (`cDirName`(333)),
  KEY `idx_dirTable_cFullPath` (`cFullPath`(333)),
  KEY `idx_QtagId` (`QtagId`)
) ENGINE=MyISAM AUTO_INCREMENT=1296 DEFAULT CHARSET=latin1;
````

## pictureTable
Main table that contains an entry for every picture and includes all main meta-data
````
CREATE TABLE `pictureTable` (
  `iPictureId` bigint(20) NOT NULL AUTO_INCREMENT,
  `cFileName` varchar(255) CHARACTER SET utf8 DEFAULT NULL,
  `iDirId` bigint(20) DEFAULT NULL,
  `ProtectionStatus` bigint(20) NOT NULL DEFAULT '0',
  `ProtectionStatus2` bigint(20) NOT NULL DEFAULT '0',
  `DateCreated` bigint(20) DEFAULT NULL,
  `DateModified` bigint(20) DEFAULT NULL,
  `iFileSize` bigint(20) DEFAULT NULL,
  `YearMonth` char(8) DEFAULT NULL,
  `YearMonthDay` char(12) DEFAULT NULL,
  `AddToDbTime` bigint(20) DEFAULT NULL,
  `iStorageId` int(11) DEFAULT NULL,
  `iWidth` int(11) DEFAULT NULL,
  `iHeight` int(11) DEFAULT NULL,
  `comment` text CHARACTER SET utf8,
  `mime` varchar(255) CHARACTER SET utf8 DEFAULT NULL,
  `dlna_pn` varchar(255) CHARACTER SET utf8 DEFAULT NULL,
  `cPictureTitle` varchar(255) CHARACTER SET utf8 DEFAULT NULL,
  `longitude` bigint(20) DEFAULT NULL,
  `latitude` bigint(20) DEFAULT NULL,
  `location` text CHARACTER SET utf8,
  `lensInfo` text CHARACTER SET utf8,
  `thumbnail` int(11) DEFAULT NULL,
  `iLike` int(11) DEFAULT '0',
  `iDislike` int(11) DEFAULT '0',
  `ChromSample` int(11) DEFAULT '-1',
  `ColorLevel` int(11) DEFAULT '0',
  `dateTime` bigint(20) DEFAULT NULL,
  `Aperture` int(11) DEFAULT NULL,
  `Exposure` int(11) DEFAULT NULL,
  `ISO` int(11) DEFAULT NULL,
  `Maker` varchar(255) CHARACTER SET utf8 DEFAULT NULL,
  `Model` varchar(255) CHARACTER SET utf8 DEFAULT NULL,
  `FocalLength` int(11) DEFAULT NULL,
  `WhiteBalance` int(11) DEFAULT NULL,
  `FlashFiring` int(11) DEFAULT NULL,
  `MeteringMode` int(11) DEFAULT NULL,
  `Orientation` int(11) DEFAULT '1',
  `ScannedFlag` int(11) DEFAULT '0',
  `InvalidFlag` int(11) NOT NULL DEFAULT '0',
  `FormatId` int(11) DEFAULT '0',
  `AttrFlag` int(11) NOT NULL DEFAULT '0',
  `iRating` int(11) DEFAULT NULL,
  `FacialFlag` int(11) DEFAULT '0',
  `LastUpdate` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `QtagId` char(64) DEFAULT NULL,
  PRIMARY KEY (`iPictureId`),
  KEY `idx_LastUpdate` (`LastUpdate`),
  KEY `idx_pictureTable_YearMonth` (`YearMonth`),
  KEY `idx_pictureTable_YearMonthDay` (`YearMonthDay`,`dateTime`),
  KEY `idx_pictureTable_cPictureTitle` (`cPictureTitle`),
  KEY `idx_pictureTable_dateTime` (`dateTime`),
  KEY `idx_pictureTable_addToDbTime` (`AddToDbTime`),
  KEY `idx_pictureTable_iDirId` (`iDirId`),
  KEY `idx_QtagId` (`QtagId`)
) ENGINE=MyISAM AUTO_INCREMENT=80305 DEFAULT CHARSET=latin1;
````
## pictureMyFavorite
Table that holds all 1-5 star ratings for every picture, by user (Note that this means the database can hold multiple ratings per picture). The addon assumes one user to be leading and reads & writes ratings only for that user (by default user 0, which is the admin)
````
CREATE TABLE `pictureMyFavorite` (
  `iPictureId` bigint(20) DEFAULT NULL,
  `UserId` bigint(20) DEFAULT NULL,
  `AddTime` bigint(20) DEFAULT NULL,
  `iRating` int(11) NOT NULL DEFAULT '100',
  `LastUpdate` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  UNIQUE KEY `iPictureId` (`iPictureId`,`UserId`),
  KEY `idx_LastUpdate` (`LastUpdate`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;
````

## pictureAlbumTable
Main table that lists all photo albums. Note that this includes both standard albums and smart albums. The add-on only works with standard albums.
````
CREATE TABLE `pictureAlbumTable` (
  `iPhotoAlbumId` bigint(20) NOT NULL AUTO_INCREMENT,
  `cAlbumTitle` varchar(255) CHARACTER SET utf8 DEFAULT NULL,
  `DateCreated` bigint(20) DEFAULT NULL,
  `DateModified` bigint(20) DEFAULT NULL,
  `albumType` int(11) DEFAULT NULL,
  `iAlbumCover` bigint(20) DEFAULT NULL,
  `Config` text CHARACTER SET utf8,
  `InvalidFlag` int(11) NOT NULL DEFAULT '0',
  `ProtectionStatus` bigint(20) NOT NULL DEFAULT '0',
  `ProtectionStatus2` bigint(20) NOT NULL DEFAULT '0',
  `owner` bigint(20) DEFAULT NULL,
  `expiration` int(11) NOT NULL DEFAULT '0',
  `LastUpdate` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`iPhotoAlbumId`),
  KEY `idx_LastUpdate` (`LastUpdate`),
  KEY `pictureAlbum_cAlbumTitle` (`cAlbumTitle`)
) ENGINE=MyISAM AUTO_INCREMENT=22 DEFAULT CHARSET=latin1;
````
## pictureAlbumMapping
Table that links photos to albums
````
DROP TABLE IF EXISTS `pictureAlbumMapping`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `pictureAlbumMapping` (
  `iMediaId` bigint(20) DEFAULT NULL,
  `type` int(11) DEFAULT NULL,
  `iPhotoAlbumId` bigint(20) DEFAULT NULL,
  `iOrder` bigint(20) DEFAULT NULL,
  `InvalidFlag` int(11) NOT NULL DEFAULT '0',
  `ProtectionStatus` bigint(20) NOT NULL DEFAULT '0',
  `ProtectionStatus2` bigint(20) NOT NULL DEFAULT '0',
  `LastUpdate` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  UNIQUE KEY `iMediaId` (`iMediaId`,`type`,`iPhotoAlbumId`),
  KEY `idx_LastUpdate` (`LastUpdate`),
  KEY `idx_pictureAlbumMapping_iPhotoAlbumId` (`iPhotoAlbumId`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1;
````




