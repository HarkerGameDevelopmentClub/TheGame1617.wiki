This guide does not (should not?) focus on the minutia of code style e.g. brace style, tabs vs spaces and all that.

Rather, its focus is on following the principles of (a) making your code easy for other people (who didn't write it and will often be trying to understand it as they edit it) to comprehend and edit without breaking it and (b) preventing commit conflicts (which waste some time as you have to go through all of the conflicted files and manually resolve them).

###Commenting

If something isn't self-evident, explain it. If it is, don't explain it.

This means omit a lot of what would be required in APCS, like @param newValue for setters and @returns for getters. They take up space without adding information.

But other things, such as in-line comments, that *weren't* strictly required (well I didn't write them anyway) can be very important, especially if you write code that (a) relies on subtle side effects of how it's written or (b) uses a fairly hard to understand algorithm.

Speaking of which, (a) should probably be avoided. Magic with ternary operator / ++ and whatnot, and "fancy" code in general, is one thing in a solo project, but here it will make it harder for anyone else to edit your code without breaking anything.

###Design

Don't do what I did in Switch (make everything in a single class with a bunch of global variables). That makes it very hard to change things (I couldn't add multiplayer without rewriting *everything* involving the player substantially) and means that a lot of commit clashes will happen when people edit different parts of the same file.

To prevent commit clashes, code should be broken up into many classes. Ideally only one person works on each class at a time, that way commits will always go smoothly (there is only a problem in commits if two people edit the same file and both try to commit).