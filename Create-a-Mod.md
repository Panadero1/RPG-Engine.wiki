### Full Modding vs Game Modes

> ###### Before we start this tutorial, I want to specify that this tutorial is specifically for adding a custom gamemode into the main title screen. It will be listed as an option when the game is first launched.
> ###### For this tutorial, every time you see the word 'mod', know that I am referring to 'game mode'

# Intro

So you want to make a mod, eh? Well you've come to the right place.

This will be a tutorial for everything you need to edit in the code to have a working mod.

# Before Modding

Before you start modding, you should have:
- An IDE (Interactive Development Environment). I recommend Visual Studio Code
- At least some experience with C# (the more you have, the better, but I tried to make it as easy as possible without much coding)
- Git experience and some software to be able to commit changes to the remote repo (I recommend GitHub Desktop)

# The Steps for Creating a Custom Mode

## Step 1. Define a New Game Mode

We'll start in Data\\GameModeCommands.cs

At the bottom of the file, you'll see a few lines that say:

    public static CommandChoices <name> = new CommandChoices (new List<Command>()
...followed by many lines of statements.

This is the list of commands that the user has access to in-game per each gamemode.

You will be creating a new one for your gamemode here. Add a statement after the last one has ended. Like this

    public static CommandChoices <YourGameModeName> = new CommandChoices(new List<Command>()
    {

    });

Replace \<YourGameModeName\> with a name that has pascal case format: `ThisIsAnExampleOfPascalCase`

Great. You've completed the first step. The next is to start adding commands into the game mode

## Step 2. Adding pre-existing commands

There are quite a few already existing commands in the Class GameModeCommands (as you probably could tell)

The first part of the document is split into two sections: Functions and Commands

Each Command has a reference to a function as well as a few useful parameters that make evaluation, parameters, and help commands much easier

Your CommandChoices is defined by initializing a list of commands. You can add whichever ones you like, and the full list can be found here: [Documentation](https://github.com/Panadero1/RPG-Engine/wiki/Documentation)

Adding is as simple as writing the name of the command. For example, you should probably add the 'exit' command.

It would look like this:

    public static CommandChoices <YourGameModeName> = new CommandChoices(new List<Command>()
    {
        _exit
    });

When adding multiple commands, remember to have a comma at the end of every line to separate them:

    ...
    {
        _exit,
        _load,
        _save
    });

## Step 3. Defining new commands

Creating a new command is not too hard, however this is where the C# experience comes into play.

Let's say you wanted to add a command called _jump and wanted it to jump over one tile and land on the one past that (like checkers)

The first thing you would need is a function to represent _jump

In the #region Functions, define a new function. For our _jump example, it will look like this.

    private static void Jump(string[] parameters)
    {

    }

We'll do the coding a bit later, but it's nice to have the function defined first

Next, go down to the #region Commands and add a new command. Our example looks like this.

    private static Command _jump = new Command(
        "jump",
        "Jumps the player in a cardinal direction over one tile and onto the next",
        new string[]
        {
            "Indicate the cardinal direction where you would like to jump"
        },
        true);

Going through the parameters one at a time, what we just entered was as follows:

1. Identifier
2. Description
3. Array of parameters that get asked
4. Boolean for whether or not this takes time to perform

If you want more information on these parameters, please see the [Documentation](https://github.com/Panadero1/RPG-Engine/wiki/Documentation) page

## Step 4. Adding your Main() function and loop
# Test it!