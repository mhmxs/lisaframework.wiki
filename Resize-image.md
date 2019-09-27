# Resize or crop image on the fly


## Resize image on the fly in LISA


The resizing is very simple in the framework, but need to enable PHP GD extension. The system store images in `webroot/media/images` directory. There is a rule in `webroot/.htaccess` witch redirec /images requests to `webroot/media/images/404.php`. If you put to the end of the image name. LISA uses PHP GD library to resize images.
```
_widthxheight.php //if you want to resize image without keep original ratio
_widthxheight.fill //if you want to resize image with original ratio
_widthxheight.crop //if you want to crop image to new dimension
```
string, and replace extension to php, the script will resize image to new dimension, but keep scale of image. After resizing store new image on hard disk, and send image in response.

Example resize:
```
<img src="/images/lisa_100x100.php" alt="Resized image" />
```