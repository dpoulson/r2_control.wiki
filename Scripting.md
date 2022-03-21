R2 Control has a very simple scripting language to do automated routines. This can be either looping scripts to randomly play sounds or twitch a servo, or a complicated routine to do flap ripples or more. To create a script, simply create a text file with the file extension of .scr in the scripts directory.

Current key words:

### sleep

* `sleep,4` - will sleep for 4 seconds
* `sleep,random,20,60` - will sleep for a random time between 20 and 60 seconds

### dome

* `dome,P2,1,50` - Triggers dome servo P2 to open, over a count of 50
* `dome,P2,0,0` - Triggers dome servo P2 to close as quick as possible

### body

* `body,LLD,1,20` - Triggers body servo LLD to open, over a count of 20
* `body,LLD,0,0` - Triggers body servo LLD to close as quick as possible

### sound

* `sound,random,happy` - Plays a random happy sound
* `sound,Theme001` - Plays the specified MP3 (case sensitive)

### flthy

* `flthy,20000` - Trigger the malfunction effect on the logics
* `flthy,40500` - Flash the logics red in time with the imperial march