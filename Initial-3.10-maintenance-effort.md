These pages discuss how to bring the mod up to speed from Stellaris 3.9 to 3.10.

Discuss problems, findings, etc.

# General and Admiral were consolidated into Commander

There are 4 distinct sections of the leader-making and core-modifying GUIs. Commander now covers both General and Admiral.

Yet PDX still has separate trait files for admirals and generals?

In the game, there is still a use for distinguishing between admirals and generals, and it would be a lot of work to re-make the GUI to be 1:1 with 3.10's classes. So we will continue to deliver the concept of "admirals" and "generals".

# There are more 3.9 subclasses than 3.10 subclasses

There are 12 subclasses in 3.10, with the Paragons update. There were more than that in 3.9.

There is code in the mod that refers to these subclasses. So we will have to drop/rename some of these subclasses in favor of 3.10 subclasses.

# Leader-maker lets players add subclasses, but mod doesnt support adding them all

We will most likely need to add support for letting players pick the subclasses in the leader-maker. It would not be fair to hide game content just because the current 3.9 code only has GUI elements for a few subclasses.