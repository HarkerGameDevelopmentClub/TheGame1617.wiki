This guide does not (should not?) focus on the minutia of code style e.g. brace style, tabs vs spaces and all that.

Rather, its focus is on following the principles of (a) making your code easy for other people (who didn't write it and will often be trying to understand it as they edit it) to comprehend and edit without breaking it and (b) preventing commit conflicts (which waste some time as you have to go through all of the conflicted files and manually resolve them).

###Commenting

If something isn't self-evident, explain it. If it is, don't explain it.

This means that you must not do the same type of commenting as in the Computer Science Curriculum.  Just give a concise description of the given field and its purpose, and explain any unclear parts.  Nevertheless, do not neglect to comment, and if there is a precondition, please mention it.

Other things, such as in-line comments, that *weren't* strictly required (well I didn't write them anyway) can also be very important, especially if you write code that (a) relies on subtle side effects of how it's written or (b) uses a fairly hard to understand algorithm.

Speaking of which, you should avoid "fancy" code in general, is one thing in a solo project, but here it will make it harder for anyone else to edit your code without breaking anything.  This does not mean you should avoid efficient code.  Efficient code and "fancy" code are not the same, so don't confuse them.  Avoid "fancy" code, pursue efficient code.

###Design

Don't do what I did in Switch (make everything in a single class with a bunch of global variables). That makes it very hard to change things (I couldn't add multiplayer without rewriting *everything* involving the player substantially) and means that a lot of commit clashes will happen when people edit different parts of the same file.

To prevent commit clashes, code should be broken up into many classes. Ideally only one person works on each class at a time, that way commits will always go smoothly (there is only a problem in commits if two people edit the same file and both try to commit).

Code Hierarchy should thus be broken into multiple files: multiple classes, enumerations, and/or abstract classes/interfaces.  The highest types in the hierarchy should be abstracts and interfaces; however, you should seek to avoid creating interfaces if they will only be used once: only use interfaces if you will need them, otherwise just make an abstract class, and then extend it with an implementation of your choice.  Interfaces tend to be helpful for classes that are one thing, but also another.  For example, a wall is a sprite, but also an object that can handle collisions.  Since not all sprites can be collided with, and not all colliding objects handle collisions equally (same may bounce off, others may disappear, others may be picked up, etcetera), the wall should extend some implementation of sprite, but also implement a collision handler interface.

###Style

Seek to make your code readable.  

    Brackets should be in the default Eclipse camel style (top on the same line as the declaration line, and last one on the empty line after the last line of code within the code block.)

    Packages, Variables & functions (methods) should be written in lower camel case (lowerCamelCase), whereas classes should be written in upper camel case (UpperCamelCase).  If you come from a scripting language and are used to lead variable names with a sigil such as "$", and you find it makes your code clearer, you may, but public methods must not have this.  In example, if you have variable "$xPosition" it's getter must be "getXPosition()" and not "get$xPosition()".

    Constants (finals) must be in full upper case (every single character).  If the name has multiple words, you must connect it with "_" so the width of the screen might be "SCREEN_WIDTH" instead of "SCREENWIDTH" which is confusing.  I recommend that function names mentioning such constants avoid also having the uppercase unless the situation calls for it.

    Temporary variables, and private variables, those which will only be seen by other fields within the current visibility, should be lead by "_" so a variable that will help iterate, one which will be trashed at the end of its function, should be named "_iterator" instead of "iterator" for readability.

    You should seek to make lines a reasonable length, so no one has to scroll.  Indent the next line if you are manipulating a very long string of method calls or characters.  Alternatively declare _temp variables to shorten lines and increase readability.  Same goes for comments (don't force people to scroll).

    To separate code, you can use a comment wall such as "///////////////////////////////////////////////////////" if you so fancy.

    You should never write things on only one line, except for getters and setters which are self explanatory.  Those can be on one line to shorten the file if you so wish.