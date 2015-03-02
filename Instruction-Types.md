# Univisual Instruction Types

This is a hopefully concise but complete summary of what every instruction in Unvisual does, and what all the options for each instruction mean.

### Play

The `play` instruction plays a note. It has three options:

* `note` controls the pitch of the note: the higher the number, the higher the note. 
* `volume` controls how loud the note will be played.
* `length` controls the number of beats that the note will be played for.

You might notice that in the actual Sonic Pi code that is being run, instead of `volume` and `length`, the options are called `amp` and `release`. That is because that's the names of those options, according to Sonic Pi, so that's what we have to use when we run Sonic Pi code, rather than the names that you would use in ordinary conversation.

### Sleep

The `sleep` instruction delays the computer from running the next instruction by a certain amount of time. You can control the number of beats that the `sleep` lasts by changing the number associated with the sleep.

### Effect

The `effect` instruction tells the computer to use a certain special effect when following the list instructions included within the effect. The different types of effect are `echo`, `distortion` and `wobble`, which all do exactly what you think they do.

Again, you might notice that in the Sonic Pi code, the actual instruction is `with_fx do ... end`. That's because that is the exact wording you have to use to make Sonic Pi understand what you mean.

### Change sound

The `change sound` instruction tells the computer to always use a different sound when playing notes in that loop from now on. There's a few different sounds to choose from, all with quite mysterious names - go and experiment with them to find out what they all sound like!

Once again, the Sonic Pi wording is different: `use_synth` instead of `change sound`. "Synth" is short for "synthesiser", a type of electronic instrument.

### Sample

A sample is a short clip of music or a short musical sound that has been recorded for use in other bits of music. You can add samples by choosing the `sample` instruction in Unvisual, and then you can choose the name of the sample that you want to play. There's quite a lot to choose from, from a single hit of a drum to spooky ambient sounds to a full drum beats. The names are quite helpful, but again the best way of finding out what they're all like is by experimenting.