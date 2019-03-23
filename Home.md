# What is this projects purpose

This is a fun/learning project and its goal is to program Minecraft in an unnecessary flexibal way.

# How did it start

I recently had the chance to play around with unity. The idea of having GameObject which can *become* everything was interesting enougth to start working on my one project. I decided to use as many Design patterns as possible, just to complicate things.

# Goal

The goal is to create an unnecessary flexibal minecraft. how unnecessary?

The game logic is stored in a file which is interpreded by a lexical analyiser which will create java code. This code will link numeres .jar files togather, because only the most basic stuff is being inplemented and anything can become everything. Therfore there are numeres interfaces which can be used to swap implementations via reflection. 

Here a list of the intended design patterns for the project:

- Singelton
- State machine
- Composite (to the extreme)
- ...

# Features

- The game logic can be swaped while the game is running, which allows for "hot fixes" or ever changing logics while playing
- A logging system which informs a server about problems that can be analysed later on
- Mod support as far as possible
- A set of config files describe the game logic including: sounds, graphics, player interactions, UI, all game elements (or in short as much as possible)
