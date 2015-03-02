# Boot Camp

If you know a fair bit about programming already, but are new to Unvisual, this page covers the basics of what you need to know to get going as quickly as possible.

### Layout of the program

The program is represented as a series of lists. The highest level list contains the tempo for the program, and contains all the loops that are to be executed. Each loop is executed concurrently with the others, and is executed forever (think `while true`). It is actually also possible to add code at this level (i.e. outside of a loop), which is executed only once, but this is unusual.

### Navigation

Use the arrow keys.

Up and down navigate different things in the current list.

Left goes up one level.

Right goes down one level, either to another list of items (such as statements), or to change the value of some parameter (such as pitch).

Health Warning: some things that are set out horizontally in the Sonic Pi code (e.g. the options for a `play` statement) still require navigation using the up and down arrow keys as per the above instructions.

### Running the code

Press enter to run the code.

Press * to stop the execution of all code.

If enter is pressed while some program is being executed, instead of restarting execution, the code in each loop is dynamically replaced with the new code. This facilitates Live Coding - the creation of music in front of a live audience, using musical code.

### Adding statements

Press the plus key to add a statement. For the different kinds of statement, see [Instruction Types](https://github.com/cambridge-alpha-team/unvisual-frontend/wiki/Instruction-Types).

If you are at the highest level, you can also press plus to add a new loop.

### Deleting statements

Press the minus key to delete a statement or a loop.

### Undo and Redo

Use Ctrl+z or ⌘+z to undo.

Use Ctrl+y or ⌘+y to redo.