#Documentation
Euphonium is a Minecraft bot, coded in Java and uses the [Fabric modding toolchain](fabricmc.net) to directly interface
with the game code. It works by simulating player keyboard and mouse input.
***
##Packages
There are five main packages in Euphonium:
1. AI
2. Command
3. Events
4. Mixins
5. Utilities
![Walk Test](Walk%20Test.gif)
![Packages](Packages.PNG)
###AI
The AI package was the most difficult part of this project.
Within the AI package are 2 subpackages: `ai.path` and `ai.strategy`. The main package
houses the `AI Controller`, which serves as the brain of the robot, which adds events to an event stack and executes
them by priority or position on the stack.
####The AI Controller
Once Events are registered and added to the queue, the event controller, known as the `AI Controller` the AI controller
has several responsibilities such as grabbing and un-grabbing the mouse, simulate key touches for player movement, stop
all active events if the user presses the kill-switch (button),
and add or remove commands to a command stack. As of now, the controller doesn't do much except simulating key touches
and listening for the kill switch.
`

    // imports
    
    public class KeyRegister {
        public static KeyBinding stop;
        public static KeyBinding resume;
        
        public static void registerKeys() {
            stop = KeyBindingHelper.registerKeyBinding(Stop.stop);
            resume = KeyBindingHelper.registerKeyBinding(Resume.resume);
	    }
    }
`

The kill switch works by 

##How Euphonium Works
Euphonium works by adding events to an event queue. These events are added to the queue by entering commands in the in-game
command line. All events have a certain weight and the event controller executes specific events according
to weight. For example, a mine event will have a larger weight than a pathfind event so the event
controller will execute the mine event first even if the pathfind event was already in the queue or was
running.
![Event Diagram](Events.png)
##Creating Custom Commands
***
![Entering Commands](2021-12-17_02.50.07.png)
***
Commands are created by [Brigadier](https://github.com/Mojang/brigadier), a command parser and dispatcher written
by Mojang.

Commands are added by specifying a certain `Command` to be run. The `command` works as a functional interface.
In this instance, `ServerCommandSource` provides context and allows you to enter arguments. Below is the
`walk` command that has one argument: `location`.

`    

    public static void register(CommandDispatcher<ServerCommandSource> dispatcher, boolean dedicated){
        dispatcher.register(CommandManager.literal("walk")
            .then(CommandManager.argument("location", Vec3ArgumentType.vec3())
                .executes((context) -> {
                    return run((ServerCommandSource)context.getSource(),
                    ((ServerCommandSource)context.getSource()).getWorld(),
                    Vec3ArgumentType.getPosArgument(context, "location"));
        })));
	}
`

We see how registering the command works as a functional interface. First, the command is added, then
an argument is defined by type, and finally it executes a function with the `ServerCommandSource` given as parameters.
***
