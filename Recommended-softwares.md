## Uploading
To upload files on your web servers, you can use a simple FTP client. I recommend [WinSCP](https://winscp.net/eng/download.php) or [CoreFTP](http://www.coreftp.com/). 

> ### Hint
> If you are using FileZilla and you are experiencing problems (corrupted files, or your game can't start), try to re-upload everything with a different FTP client. A lot of my customers experienced troubles and corrupted files while using FileZilla.
>
> ![Corrupted](https://github.com/manhunterita/PATCH/blob/master/wiki_images/corrupted_game.png)

## Installer
When distributing your Launcher to your users, you also want to perform some setup tasks the very first time a player opens the Launcher.
An installer software can help you on this. I recommend [InnoSetup](https://jrsoftware.org/isinfo.php) and [NSIS](https://nsis.sourceforge.io/Main_Page).

You can find an InnoSetup pre-configured sample for PATCH [here](https://github.com/emanzione/PATCH/tree/master/InnoSetup).

## Web Servers
To serve files you need to host them on a web service or you need to set up a web server. In the case you want to self-host your files on a web server, I usually recommend [Apache](https://httpd.apache.org/) or [nginx](https://nginx.org/en/).

### Local web servers
If you want to install a local web server for testing purposes, preconfigured packages exist: check out [WAMP](https://sourceforge.net/projects/wampserver/) or [XAMPP](https://www.apachefriends.org/it/index.html).