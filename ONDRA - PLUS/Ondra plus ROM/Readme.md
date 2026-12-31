# Ondra+ 16kB ROM

Homebrew 16kB ROM based on SSM-ROM ´87 including modified BASIC EXP v5.0/G named SSM BASIC.
 
You can read the development story in [this article](https://www.ondraspo186.cz/2023/11/08/ondra-navrat-do-budoucnosti-roku-1987/) (Czech language)

### Docs

I've created a user manual which is the same look as the Ondra's SSM manuals. See the PDF file in the directory.

![](https://github.com/72ka/Tesla_Ondra/blob/main/Ondra%2B/img/prirucka.png)

### Changelog

v2.0 - boot from the OndraSD card on start (_BOOT.BIN in the card root, Space skips it)
     - "Load from network" waits for a quiet line, so the loader is not caught mid-transfer
     - faster text output in BASIC (scrolling, character drawing, keyboard test)
     - fixed SAVE/LOAD hanging with a beeping speaker (SP210 control jumped into the serial input routine)
     - fixed the default extension (.BAS/.BIN) for LOAD/SAVE without one (LOAD "" searched for .INN)
     - fixed KOI8-CS2 -> CP852 table for printing
     - source rewritten into a structured project, minor space savings

v1.6 - TURBO 4 MHz support (tape and serial timing constants switched by CPU speed)
     - LEDs no longer stay lit after start
     - Space or joystick FIRE confirms the main menu item

v1.5 - fixed interrupt initial mode (the older Ondra+ doesn't start on some hardware at all)
     - version info added to main screen
     - minor non-visible improvements to save some bytes
     
v1.4 - fixed Melodik mute on start/restart
     - fixed NMI jump

v1.3 - Added Melodik mute on start/restart
     - fixed Basic CLSG and CLS command for the correct videoRAM area

v1.2 - Added tape head adjustment utility

v1.1 - Fix for some games which using same zero-page area

v1.0 - Initial version


### Screens

Some screenshots from emulator.

![](https://github.com/72ka/Tesla_Ondra/blob/main/Ondra%2B/img/screen01.png)

![](https://github.com/72ka/Tesla_Ondra/blob/main/Ondra%2B/img/screen02.png)

![](https://github.com/72ka/Tesla_Ondra/blob/main/Ondra%2B/img/screen03.png)

### Installation

Just burn the *.bin files to two 2764 EPROMS and put them in Ondra. Don't forget to switch your Ondra to use 16kB chips - short junctions B-C instead of A-B.

### Video preview

Here you can see this ROM in action, even with the remote control of SP210 data recorder.

https://www.youtube.com/watch?v=DKXY0DGUy0w&t=3s

### License

MIT license
