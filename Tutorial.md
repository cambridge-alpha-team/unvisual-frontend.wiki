If you've never used Unvisual before, this page teaches you step by step how to use it. It assumes that you don't know anything about programming, so give it a try!

### Contents

* [Contents](http://github.com/cambridge-alpha-team/unvisual-frontend/wiki/Tutorial#contents)
* [Navigation](http://github.com/cambridge-alpha-team/unvisual-frontend/wiki/Tutorial#navigation)
* [Your first sounds](http://github.com/cambridge-alpha-team/unvisual-frontend/wiki/Tutorial#your-first-sounds)
* [Editing the code](http://github.com/cambridge-alpha-team/unvisual-frontend/wiki/Tutorial#editing-the-code)
* [Adding new code](http://github.com/cambridge-alpha-team/unvisual-frontend/wiki/Tutorial#adding-new-code)
* [Adding a new loop](http://github.com/cambridge-alpha-team/unvisual-frontend/wiki/Tutorial#adding-a-new-loop)
* [Deleting things](http://github.com/cambridge-alpha-team/unvisual-frontend/wiki/Tutorial#deleting-things)
* [Undeleting things](http://github.com/cambridge-alpha-team/unvisual-frontend/wiki/Tutorial#undeleting-things)
* [Experimenting and Live Coding](http://github.com/cambridge-alpha-team/unvisual-frontend/wiki/Tutorial#experimenting-and-live-coding)

### Navigation

To navigate your code in Unvisual, you use a series of menus. It works a bit like folders for storing files in on your computer: you might have a folder where you keep all your documents, and in that folder you might have different folders for different things (maybe one for work, one for your music, one for games), and in those folders you might have the files that you need.

In Unvisual, you have one menu to choose which "loop" you want to look at, then within that loop you might have lots of different musical instructions that you want to execute, each of which might have several different options which you can edit.

To look at what different options you have in the menu you are currently looking at, you can use the up and down arrow keys. To select and edit what is currently selected, you can use the right arrow key. If you want to go back to the menu you just came from, you can use the left arrow key.

Let's give it a go.

### Your first sounds

When you first [open Unvisual](http://localhost:8000) (click that link if you have the program running), there will be some very simple code already loaded for you to have a look at and change. To start with, you'll be on the main menu. The first option you have is the tempo (speed) of the music. The rest of the options are different loops. A loop is a sequence of musical instructions that the computer will follow over and over again.

Let's have a look inside loop number one. If you press the down arrow key, then you will select loop number one instead of the tempo, which is the first option in the menu. To select loop number one and have a look at the musical instructions inside it, press the right arrow key.

<!--- if the default code changes, this will need changing -->
Now we're looking at a different menu: the list of musical instructions in loop number one. You can press up and down to have a look through the different instructions. At the moment, there should be two different instructions - one that says `play`, and another that says `sleep`. We'll find out properly what these do later, but for now all you need to know is that the `play` instruction is telling the computer to play a note and that the `sleep` instruction is telling the computer to wait a bit before following the next instruction.

If you remember, the computer will keep following the instructions in a loop over and over again. What do you think repeating a `play` and then a `sleep` again and again will sound like? To listen to the code, all you have to do is press enter, and it will all play, so try that now and have a listen! Press * to stop it from playing, if you want.

### Editing the code

Let's change which note is played. If you use the arrow keys to select the `play` instruction, you can press the right arrow key to have a look at the different options for that instruction. We'll find out what all the options are for later, but for now all you need to know is that the first one, `note`, is the pitch of the note.

If you select `note` with the arrow keys, and press the right arrow key, you can use the up or down arrow keys to choose a new note to play. To hear what your new note sounds like, press enter (as always), and to stop it playing, press *.

Now that you know how to change the options for an instruction, maybe see if you can try and change the length of the `sleep` instruction. If you manage this, maybe you could try using the arrow keys (remember left goes back to the previous menu) to go back to the main menu and change the tempo.

### Adding new code

It's good to be able to change the options for an instruction, but if you only ever have one `play` and one `sleep`, your music isn't going to be that exciting! Let's try adding some more musical instructions.

Use the arrow keys to navigate to the list of instructions in loop number one. If you press the down arrow key to navigate to the bottom of the loop, then the instruction you add will be put at the end of the loop. Then, to add a musical instruction, press the plus key. You'll be give a list of different types of musical instruction to choose from - perhaps choose play for now (press the right arrow key to select), to add an extra note to the loop. As always, press enter to here what your code sounds like!

The music might not sound how you expect it to. If the instructions for loop number one are a `play`, then a `sleep`, then a `play`, you might have been expecting to hear two beeps being played one after the other. However, as soon as the computer has done the last instruction in a loop, it goes straight back to the top of the loop and starts again straight away. If the last instruction is a `play`, and the first one is too, then the computer will play them straight after each other. It does this so quickly, in fact, that it sounds like they're playing at the same time.

If you don't want them to play at the same time, try adding a `sleep` instruction at the end of the loop. The `sleep` instruction tells the computer to wait before going back to the top of the loop, so the notes should sound at different times.

### Adding a new loop

Having the computer go round one loop of musical instructions is good, but it might be more exciting if we had than one of these loops going on at a time. Let's try to add a new loop!

Use the arrow keys (particularly the left one) to go back to the main list - the one which at the moment probably has just the option to adjust the tempo, and loop number one of instructions. To add a new loop, just press the plus key, as if you were adding a new instruction, say that you want to add something *after* the current loop, and choose `loop` from the list of things to add.

There should now be a loop number two, containing some default code for you to edit so that it sounds as you want it to sound. You can look at and change the instructions in loop number two in exactly the same way as you did for loop number one. Now, when you press enter to listen to the music, the computer will go through the instructions in both loops at the same time, separately and independently! It's like the loops are the instructions for two different instruments in a band.

You can add as many loops as you like in exactly the same way - just go to the list of loops, and press plus.

### Deleting things

Now you know how to add new loops and musical instructions, but what if you change your mind and decide you don't them any more? It's quite simple: to delete the thing that's selected, all you have to do is press the minus key.

### Undeleting things

Now you know how to delete loops and musical instructions, but what if you change your mind and decided you didn't actually want to delete the thing you just deleted? It's quite simple: just use the normal undo key combination (`Ctrl+z` on some computers, `⌘+z` on others).

In fact, you can use this key combination to undo as many things as you like! And just as you might expect, you can redo anything that you've undone: just use the key combination of `control+y` (or `command+y`).


### Experimenting and Live Coding

That's all you need to really know to start having fun and making interesting music! You might have noticed that there are other things you can add when you press plus, and other options for some instructions which you can change - those are explained on other pages in this wiki, or you can just try adding or changing them and seeing what happens.

The idea of this project is that you can use Unvisual to make music as easily as possible. A new way of performing music that has started to become popular is called "Live Coding". A performer (or group of performers) uses a language like Unvisual to build up music from nothing, in front of a live audience. After you've practised making music for a while, maybe you could have a go at showing a couple of friends or family members!

The one extra thing that you might like to know to help you with this is that if you press enter without stopping the music by pressing * first, then the musical instructions are updated for each loop *as the computer is following them*, so that there is no break in the music when you make a change.

Have fun!