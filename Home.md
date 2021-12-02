Welcome to the c2c-64 wiki!

!!  This wiki is still under construction !! Expect information to be moved around as the content in the wiki grows ;)

## Description of the C2C-64 external connectors and buttons

![Input and output connections](https://github.com/jsanpe/c2c-64/raw/master/images/input-output.png)

The C2C board has been designed so each side of board has a different well-defined purpose. In the picture above you can see the input and output connection sides. On the input side we have video input connections for Composite and S-Video. Both can be populated simultaneously, and the `video source` (described below) can be used to swap between them. On the output side we have the video output connections. Two different types of connectors are provided: 3 RCAs for the three channels (either YPbPr or RGsB) and 1 TRRS 3.5'' minijack. Both carry the exact same signals, but only one should be used at the same time as the outputs are not buffered.

![Buttons and UART pins](https://github.com/jsanpe/c2c-64/raw/master/images/buttons.png)

The C2C board has two additional sides. On the buttons side there are 3 buttons that allow to control different aspects of the C2C:
- Video Source: Allows to swap between Composite and S-Video inputs. Although both inputs can be connected to different video sources, only one input can be forwarded to the output at a time. When Composite video is selected, there is a Yellow led right next to the button that is switched on. When S-Video is selected, this led is switched off.
- Menu Up/Down: When the C2C detects the presence of the optional OLED screen, these buttons can be used to navigate through the built-in menu system. To enter the menu, you will need to press both buttons (Up + Down) at the same time. When this event is registered, the OLED screen will display the menu, and the buttons can then be used to browse Up and Down the options. While the Menu mode is enabled, the `video source` button serves to interact with the menu (changing values and entering sub-menus). The menu mode can only be exited by navigating down to the last item called `back` from the root menu.