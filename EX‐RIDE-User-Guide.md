*As the title suggests, this is a guide only, and may be outdated for short times as updates happen to the alpha versions of this software.*

## Download / Install

- Available only for Windows at this time.
- Download latest version from [here](https://github.com/Kebbin-n-Ko/software/releases).
- Run the installer.
  - You will likely need to navigate the Windows warnings, and find a [Run Anyway] option.
  - Installing does not currently create a [Start Menu] item.  
You will need to open File Explorer, and find the folder you chose to install into.  
- Run the EX-RIDE.exe file. Maybe make a shortcut to it on your Desktop.

## Navigation of the layout

- Click & drag using the mouse wheel button to pan.
- Scroll the mouse wheel to zoom.

[working on adding navigation input options, to cater for laptop touchpads, etc]

### Zoom animation

By default, the zoom function redraws the screen at the new scale by jumping directly to the new size on screen.  
You can try activating the smooth zoom animation if you are using a newer PC with a reasonable graphics card.

- In the 'View' menu, click the 'Animate Zoom' option until it shows "true".

If your computer is very slow redrawing the screen when zooming, you can try disabling the smooth zooming function:

- In the 'View' menu, click the 'Animate Zoom' option until it shows "false".

### Reset view

If the scale and position of the layout view becomes disorienting or stuck, you can reset the view to its original position.

- In the 'View' menu, click 'Reset View'.

## Object interaction

- Click & drag to shift objects.
- Right click to edit object properties.
- Click on objects to activate (send </> to the CS).
- Ctrl + click & drag allows rotating objects (sends servo </>).

## Select background image

You can choose an image file from your computer to display as a plan/backdrop for placing the interactive objects onto.

- From the 'File' menu, select 'Background Image', and a file chooser dialogue will pop up.
- Browse to the directory where your image file is saved.
- Select your image file, and click [Open].

## Connecting to CommandStation-EX

This software is designed to interact with your layout through a DCC++EX Command Station, designed by [DCC-EX](https://www.dcc-ex.com), and known as CommandStation-EX.  

### Serial Configuration window

Once you have built and tested your Command Station, you can plug it into a PC serial port, usually a USB port, and setup EX-RIDE to communicate with it.

- Under the 'File' menu, click 'Connect Serial'. This opens the Serial Configuration window.
- Check the list on the left side, to see that your device is listed.
  - If you have an Arduino clone, you may see it listed as 'USB-SERIAL CH340' or similar.
  - You may need to resize the window to view the entire list, and see the input field.
- Type the Index # only of the desired connection item in the input box. Do not press [Enter].
- The default values for the remaining settings should suffice, but can be altered if required.
- Close the Configuration window, and the connection should be made.
  - You can check this firstly by noticing that the 'File' menu item now says 'Disconnect Serial'.
  - You can also check the connection by opening the Serial Monitor. See below.

### Serial Monitor window

There is a Serial Monitor window to view data commands being sent and received, and an input function where you can directly type and send commands as well.

- Under the 'View' menu, click 'Serial Monitor'.
- In the Serial Monitor 'Options' menu, you can choose to disable the window being displayed on top of all others.

## Testing and Feedback

For those who choose to test this software, your feedback can greatly help to progress development, and remove the inevitable bugs more quickly.  
You can report your experience on the [Discord server](https://discord.gg/AUxvMZH9VZ). Thanks!