# How to convert 8x16 (or 8x8 bitmap fonts) to webfont

## Step 1: Find the font
Find and extract the font of the magazine from the .EXE - you can usually recognize them by being a N-byte aligned pattern (where N is the font height in pixels) with the first and last two bytes being 00, like so:

![image](https://user-images.githubusercontent.com/1702533/147385918-8e75c364-9452-4717-8fda-8deb48902ef4.png)

Most fonts don't redraw the block characters, so certain patterns like these have a good chance of being identical across the board:

![image](https://user-images.githubusercontent.com/1702533/147385935-728b74fc-2831-4776-868f-09260f650c76.png)
