# How to convert 8x16 (or 8x8 bitmap fonts) to webfont

## Step 1: Find the font
Find and extract the font of the magazine from the .EXE - you can usually recognize them by being a N-byte aligned pattern (where N is the font height in pixels) with the first and last two bytes being 00, like so:

![image](https://user-images.githubusercontent.com/1702533/147385918-8e75c364-9452-4717-8fda-8deb48902ef4.png)

Most fonts don't redraw the block characters, so certain patterns like these have a good chance of being identical across the board:

![image](https://user-images.githubusercontent.com/1702533/147385935-728b74fc-2831-4776-868f-09260f650c76.png)

For 8x16 fonts, you're looking for 8 (width) x 16 (height) x 8 (bits) = **4096 bytes** of data

## Step 2: Once extracted, turn it into a bitmap

This can be done with some simple scripting; a PHP example would be like this:
```php
function fontToBitmap($fontData,$filename)
{
  $i = imagecreate(16*8,16*16);
  imagefill($i,0,0,imagecolorallocate($i, 255, 255, 255));
  $black = imagecolorallocate($i, 0,0,0);
  for($c=0;$c<256;$c++)
  {
    $cx = (int)($c % 16) * 8;
    $cy = (int)($c / 16) * 16;
    for($y=0;$y<16;$y++)
    {
      for($x=0;$x<8;$x++)
      {
        if (ord($fontData[$c*16+$y]) & (1<<$x))
        {
          imagesetpixel($i,$cx+8-$x,$cy+$y,$black);
        }
      }
    }
  }
  imagepng($i,$filename);
}
```
The result should look something like this:
![image](https://user-images.githubusercontent.com/1702533/147386007-aef4067b-bff0-4d13-b7c0-930d8f0f0626.png)
