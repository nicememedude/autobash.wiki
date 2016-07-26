## Using the LAMP stack script

This script installs Apache, MySQL, PHP, and installs and configures phpMyAdmin.


`$ sudo wget -O lamp.sh https://raw.githubusercontent.com/nicememedude/autobash/master/lamp.sh`

`$ sudo sh lamp.sh`

Easy as that!

## Using the ShareX Upload bash script
Credits to [JoeGandy](https://github.com/JoeGandy/ShareX-Custom-Upload) for the upload script base!

This bash script creates an upload script on your server for use with ShareX.

`$ sudo wget -O sharex.sh https://raw.githubusercontent.com/nicememedude/autobash/master/sharex.sh`

`$ sudo bash sharex.sh`

You may be asking, "Well what do I do with this sharexconfig.json file?"  
Well, you have three options.  
1: You can copy the link to your config file, and import as URL  
2: You can right click -> Save As somewhere on your computer and import as file 
3: You can copy all of the data and import from clipboard



Be sure to `rm /var/www/html/sharexconfig.json` after you grab your details!