# Quick Customisation Tasks

A couple of tasks that you can perform to customise the system

## Some basic key combos
```
<alt><shift>+a Close the auto complete window
<alt>+a open the auto complete window
<alt>+m Maximise window
<ctrl><alt>+n Next Window
<ctrl>+d file manager
F1 Help

Scroll up and down with the cursor keys
<space> over a file or directory to open
<esc> save and exit file
<ctrl><alt>+t New Window
<ctrl><alt>+x close window

F5 Compile and run
```
## Editing Key combos
```
<ctrl>+<cursor right> end of line
<ctrl>+<cursor left> start of line
<shift>+<cursor keys> highlight text
<ctrl>+<insert> copy
<shift>+<insert> paste
<ctrl>+f find - enter search term - <esc> to action
<ctrl>+g goto line number
<ctrl>+l text formatting menu (<space> on the abort at the bottom to exit without making a selection)
<ctrl>+t toggle text raw/formatting
```

## Change the Autocomplete standby text
```
Ed("/Doc/StandBy.DD');
```

This is the Text that is presented in the Autocomplete window when it is in "Standby"

Change the items the text then hit `<esc>` to save

## Change the default system colours
```
Ed("/Adam/Gr/GrPalette.HC");
```
Find the Red in CBGR48
`0xAAAA00000000`

change it to something else like
`0x555577779999`
 hit `<Esc>` a few times
`Reboot; `

to restart

## Stop the blinking

```
Ed("/Adam/DolDoc/DocRecalc.HC");
```
Goto line 916
```
<ctrl>+g
```
916
`<Esc>`

// Comment out the case DOCT_BLINK: block (six lines) 
hit `<Esc>` a few times to save and exit
`Reboot;`
