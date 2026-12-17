Making your own XyrOS apps (.xapp)
==================================

A .xapp file is a plain text file. Put it on the SD card
(root or APPS folder), it appears as an icon on the desktop.
Double-click the icon to run it. Friends can send you .xapp
files - they are safe: XyrOS only runs the commands below,
no real code, no access to your files.

Start from an example (HELLO.XAPP, DICE.XAPP, TODO.XAPP in
the APPS folder) and change it in any text editor.
NEW in v2.8: XyrStudio on the desktop edits .xapp apps
directly on the Pi - templates, Open, Save, Save as and
Run (example: APPS/STUDIO1.XAPP).

Lines
-----
# comment
name: Dice                  app name
title: Dice Roller          window title
icon: D                     one letter for the icon
color: purple               blue green red purple orange
                            teal pink yellow black white
var rolled = 0              a variable (number or text)
text: You rolled {rolled}   text, {var} is replaced live
button Roll: random rolled 1 6; beep; save
input: Type here...         text field (keyboard)
list                        shows the saved list
draw circle 220 70 42 yellow
draw rect 180 40 90 90 white
draw line 20 20 200 20 blue
onstart: say Welcome!       runs once when the app opens

Button commands (separate with ;)
---------------------------------
add <var> <n>        count up          sub <var> <n>  count down
set <var> <value>    set number/text   reset <var>    back to 0
random <var> <lo> <hi>   dice roll
say <text>           status line at the bottom
append               input text -> list
clearinput           empty the input field
clearlist            empty the list
save                 save vars + list to the SD card
beep                 flash + beep status (no speaker yet)
open https://...     open a web page in the Browser

Saved data goes to APPS/<NAME>.DAT and is loaded again when
the app starts. Limits: 32 elements, 16 variables, 16 list
items - plenty for small apps. Have fun!
