# What is this projects purpose

This is a fun/learning project and its goal is to program Minecraft in an unnecessary flexible way.

# How did it start

I recently had the chance to play around with unity. The idea of having GameObject which can *become* everything was interesting enough to start working on my one project. I decided to use as many Design patterns as possible, just to complicate things.

# Goal

The goal is to create an unnecessary flexible Minecraft. how unnecessary?

The game logic is stored in a file which is interpreted by a lexical analysis which will create java code. This code will link numerus .jar files together, because only the most basic stuff is being implemented and anything can become everything. Therefore there are numerus interfaces which can be used to swap implementations via reflection. 

Here a list of the intended design patterns for the project:

- Singleton
- State machine
- Composite (to the extreme)
- ...

# Features

- The game logic can be swapped while the game is running, which allows for "hot fixes" or ever changing logics while playing
- A logging system which informs a server about problems that can be analyzed later on
- Mod support as far as possible
- A set of config files describe the game logic including: sounds, graphics, player interactions, UI, all game elements (or in short as much as possible)
