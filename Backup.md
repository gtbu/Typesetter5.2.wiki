Typesetter has under 'Tools -> Export' buttons for backup and restore. The function saves only the directories addons, data and themes.
* You can choose between **zip** , bzip , gzip and tar. Zip is recommended, because at the moment tar takes very long and saves only the data and addons - directories. 
* Tar is based on Phar which is not designed for speed. 
* The Cms hangs during backup or a while 
! 
* The archives are stored in data/_exports  and appear as a list. You can choose an archive and klick on 'revert' to restore it.