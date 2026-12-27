VICE 3.11 - native macOS (Aqua) version for Apple Silicon
r3Silic0n, 2026-12-26

This is an unofficial version, made by r3Silic0n (Csaba Virag). VICE itself is the
work of the VICE team, who have nothing to do with this version: please don't report
its problems to them. There is no warranty of any kind.

Requires macOS 11 or later on an Apple Silicon Mac. Nothing else has to be
installed: all libraries are built in, each application carries its own ROMs.

  x64sc    Commodore 64          xplus4   Plus/4, C16
  x128     Commodore 128         xpet     PET
  xvic     VIC-20                xcbm2    CBM-II 6x0/7x0
  xscpu64  C64 with SuperCPU     xcbm5x0  CBM-II 5x0
  x64dtv   C64 DTV               vsid     SID player
  tools/   c1541, petcat and cartconv for the Terminal

FIRST START
The applications are not notarized by Apple. Unzip, then in Terminal:
  xattr -cr <path of the VICE folder>
Then move the applications wherever you like, e.g. to /Applications.

WHAT IS NATIVE
- Menu bar with every function of the emulators
- Settings window (Command-comma) in the style of the System Settings: sections
  with icons, search, sliders and fields that work in place
- File panels; "Autostart image" lists the directory of disk and tape images and
  can start any program from them. Every panel remembers its last folder.
- Disk and tape panels like in the GTK3 version: files, the contents of the
  selected image next to them, Attach / Load and Autostart buttons, filter
- Screenshots: File > Screenshot to Desktop (Option-Command-S), or
  File > Save PNG screenshot to choose the name; more formats under
  File > Save media file > Create screenshot
- Status bar: speed, tape, drives. Click on them for their menus.
- VSID: music player with playlist, HVSC and a mini player
- Monitor in its own window with command history (up/down) and buttons
- Message, text, slider and snapshot slot dialogs, help texts, About window
Files can be dropped on the window or on the application icon.

CHANGES
2026-12-26  RELEASE v3.11-261226, macOS build 261226.8
2026-12-26  The complete source is part of the package. Every file of VICE that was changed
            says so. The programs work the same as in build 261226.7.
2026-12-26  The About panel shows the number of the macOS build next to VICE's version. It's
            also in the log, in README.txt and in the name of the folder.
2026-12-26  Fixed: a screenshot to the desktop was only saved after the pause had ended.
2026-12-26  Sound can be recorded as MP3, FLAC and Ogg Vorbis. MP3@64 and the userport
            FunMP3 player play MP3 files. USBSID-Pico: with one of these on USB when the
            emulator starts, it's in the list of the SID models; not tried with a real one.
            Fixed: a sound recording started from the menus could end in "Recording device
            ... doesn't exist!". Movies get the extension .avi if none is given.
2026-12-26  The disk, tape and cartridge windows show at once when something changes in
            the folder or a volume is mounted; the selection and the place stay.
            Restoring defaults (settings, shortcuts, controllers) and clearing the
            shortcuts or a fliplist ask first, also from the menus and by keyboard.
2026-12-26  Settings: arrows instead of the buttons, a click anywhere in the row works.
            Restoring the default settings and clearing all shortcuts ask first.
2026-12-26  Status bar: "Rec" is always there. Click on it to record video, sound or
            events; while recording it shows the time, and a click stops it.
2026-12-26  VSID: the hidden picture is no longer drawn, and the music has a thread of its
            own, so that menus, dialogs and scrolling don't stop it. The SID menu has all
            engines, models and other SID settings of VICE. Voices and filter are in the
            pop-over of the slider button, the controls are in line, and the playlist and
            the HVSC list keep their places. Looking up songs in HVSC is much faster.
2026-12-25  Fliplists for every drive, and for the second drive of dual drives. In the
            menu of the drives in the status bar: next and previous disk, the list itself
            with the attached disk marked, add several disk images at once, remove, clear,
            load and save. The status bar shows which disk was attached.
2026-12-25  VSID has a window of its own, after the music player of droiD64: playlist
            (m3u files, order by dragging), HVSC browser with song lengths and STIL,
            level meters and waveform, seeking, fast forward, repeat, chip, PAL/NTSC,
            voices, filter, volume, and a mini player that stays in front. HVSC can be
            downloaded and updated from the HVSC tab.
2026-12-25  "Attach read-only" in the disk and tape windows: programs can't change the
            image. Disk drives keep it, it's the same switch as in the drive settings.
            Settings > Autostart: a double click on a disk or tape image can start it
            instead of attaching it.
2026-12-25  Define Keys and Controllers: one window to set up the joystick keys and the game
            controllers. Click a direction, then press the key, button or stick. "Set
            All" asks for the directions and fire in turn, what is pressed lights up.
            It's in the joystick menu of the status bar and in Settings > Joysticks.
            Controllers can be connected while the emulator runs.
2026-12-25  Tape window: Attach / Load loads the first program if none is selected.
            With the Option key it only attaches the image.
2026-12-25  Settings that were changed are saved when the settings window is closed.
2026-12-25  The status bar in full screen: move the pointer to the lower edge.
            The VICE manual in the Help menu. Volume of the Datasette sound in the
            sound pop-over. Settings > General: pause while the settings are open.
            Settings > Monitor: font, size, colours, lines to keep. PET: diagnostic
            pin. A video recording no longer ends when a disk is attached.
2026-12-25  More in the status bar, still in one line: joysticks, recording time, and
            icons for the picture and the sound with sliders in a pop-over, which work
            while a program runs. Right click on a drive or the tape: contents of the
            image, a click starts the program. Tapeport devices in the tape menu.
            Command-P: "Paused" is shown at once, holding the keys a bit longer does
            not continue the emulation, works in the settings window too.
2026-12-25  Dropped files are opened in another way, nothing happened after the drop.
2026-12-25  Fixed: files could not be dropped on the right side of the cartridge panel.
2026-12-25  Settings > Keyboard Shortcuts: click a shortcut and press the new keys, Delete
            removes it. They are saved at once, for each emulator separately.
            Cartridge panel like those for disks and tapes: name, type and chips of the
            image are shown before it is attached.
2026-12-25  F12 doesn't open the old text menu on the emulated screen any more, and
            "Define UI keys" is gone with it: everything is in the menu bar.
2026-12-25  Keyboard mapping "Hungarian (hun)" for the Plus/4 and C16 too, from the
            positional keymap of the Cocoa version.
2026-12-25  Keyboard mapping "Hungarian (hun)" for the C64, SuperCPU and DTV: the keys are
            where they are on the C64 (@ * : ; = beside Return), whatever is printed
            on them. From the positional keymap of the Cocoa version. With it F12
            is RESTORE. Own keymaps can do the same with the !POSITION keyword.
2026-12-25  New settings window: sections with icons, search, switches, pop-up menus,
            pages with a way back. Colours, volume and other values change while
            the slider is being moved, numbers and texts are typed in place.
2026-12-25  Images and folders can be dragged from the Finder to the disk and tape
            panels.
2026-12-25  Drive settings are in the Settings menu, between machine and sound.
2026-12-25  Fixed: the Option-Command shortcuts did not work from the keyboard.
2026-12-25  Disk panel like the tape panel. Command-R resets the machine (Command-F9
            still works), Option-Command-R fits the window to the picture.
2026-12-25  Drive menu in the menu bar. The picture follows while the window is being
            resized. Status bar: true drive emulation can be switched in the menu
            of the drives, which also opens the settings of the drive.
2026-12-25  Fixed: the tape panel did not show the contents of the tape.
2026-12-25  New tape panel. Screenshot entries at the top of the File menu, quick
            screenshots go to the Desktop. The status bar now shows the tape.
2026-12-24  First version.

NOT BUILT IN
Ethernet: macOS only lets the administrator use the network card directly.

SETTINGS
Stored in ~/.config/vice/sdl-vicerc, shared with the official SDL2 version.

LICENSE AND SOURCE
VICE is free software under the GNU GPL version 2 or later (COPYING.txt). Its authors
and copyright notices: VICE-README.txt. The ROM files are not covered by the GPL, they
are copyrighted by Commodore Business Machines and others, see the end of that file.
The licenses of the libraries that are built in: THIRD-PARTY.txt.

Based on the 3.11 release, revision 46552 (https://vice-emu.sourceforge.io), modified
in December 2026. The complete source is in the folder "source":
  vice-src.tar.xz         this version of VICE; the scripts it was built with are
                          in its folder "macos"
  libraries-src.tar.xz    the libraries that are built in, unchanged
  vice-3.11-aqua.patch    all changes to VICE 3.11
It is also at https://github.com/r3tr0hun/Vice-MacOS. To build it on a Mac:
  ./autogen.sh && ./configure --enable-sdl2ui --enable-cocoaui && make
