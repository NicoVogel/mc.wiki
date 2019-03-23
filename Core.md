# Purpose

The core project provides the core functionality. It is ment to do the most basic stuff like binging all things to gather and providing interfaces / abstract classes to work with. 

# Core Classes (mc.core)

As it was planned from the beginning, everything starts with a **GameObject**. This Gameobject is capable of receiving functionalliti by adding a **Component**. One Component holds all information which is needed for this functionallity. For every Component exists one **Controller** which uses the Component data to implement the functionallity. 

These three classes represent the most basic implementation of everything and will be used to create everyting.

# Enigne (mc.core.engine) 

There is an **Engine** interface which provides all information so that the core is capable of communicating with the engine. Because the Engine is ment to be exchangebale.

To receive user inputs the class **InputManager** can be used.

# Event (mc.core.event)

This is probably the most 'ugly' thing in this project. I started programming in C# and I personally thing the event handling is beeter solved there, so I programmed something not as comfortable as in C#, but better then the Java implementations I know (dont know as many, because I don't program UI in Java).

The Idea is that there are two interfaces **EventListener** which is used to notify another class (its a FunctionalInterface) and **EventProvider** which is used to subscribe and unsubscribe an event. The class **Event** implements the EventProvider interface and has an attribute HashSet<EventListener>. Furthermore it has the method *invoke* which is not part of the EventProvider. By having a private event attribute and a public getter for EventProvider the invoke method is only visible in the class which has the event as reference. This is obviosly not secure, because you can always cast the EventProvider to an Event. Depending on the situation is a good or a bad thing.

short example:
````java

public class Example {
	private Event<Integer> onAdd = Event<>();
	private List<Integer> list = new ArrayList<>();

	public EventProvider<Integer> OnAdd() {
		return this.onAdd;
	}

	public void add(int value) {
		if (this.list.add(value)) {
			this.onAdd.invoke(this.list, value);
		}
	}
}

public class Main {
	public static void main(String[] args) {
		Example e = new Example();
		e.OnAdd.add((value) -> System.out.println("The number " + value + " was added"));
		e.add(5);
	}
}

````

There is another downside to my approach, it needs a method which removes all listener dependencies to make sure that the Event is cleaned by the garbage collector. So there is an interface called **Disposable** which simply adds the method dispose to a class. Every class which has a Event as its attribute should implement this interface so that the heap can stay clean. To compensata a little for the fact of disposing every event I created a class called **Disposer** which takes *n* Disposable impelentations as input and simply calls the method for each of them. 

# Logic (mc.core.logic)

Not yet implemented, but this will contain code which manages the statemachines for each individual ID. One ID equals one type of thing in the game. So the logic managed here and *n* things can exist of this type and simply access it's functionallity here.

# Settings (mc.core.settings)

Not yet implemented, but it will manage the settings for the game, like mapping inputs and which Engine implementations should be used...

# Update (mc.core.update)

Not yet implemented, but it will be used as a universal call update method thing. So that stuff like groth of plants is possible.

# World (mc.core.world)

Represents one world in minecraft and is used to inform the engine about changes in it. The world generation will also be part of it, but not yet implemented.

