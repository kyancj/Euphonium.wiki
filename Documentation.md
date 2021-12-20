# Documentation
Euphonium is a Minecraft bot, coded in Java and uses the [Fabric modding toolchain](fabricmc.net) to directly interface
with the game code. It works by simulating player keyboard and mouse input.
***
## How Euphonium Works
Euphonium works by adding events to an event queue. These events are added to the queue by entering commands in the in-game
command line. All events have a certain weight and the event controller executes specific events according
to weight. For example, a mine event will have a larger weight than a pathfind event so the event
controller will execute the mine event first even if the pathfind event was already in the queue or was
running.
![Event Diagram](Events.png)
## Packages
There are five main packages in Euphonium:
1. AI
2. Command
3. Events
4. Mixins
5. Utilities

![Packages](Packages.PNG)
***
## AI
The AI package was the most difficult part of this project.
Within the AI package are 2 subpackages: `ai.path` and `ai.strategy`. The main package
houses the `AI Controller`, which serves as the brain of the robot, which adds events to an event stack and executes
them by priority or position on the stack.
### The AI Controller
Once Events are registered and added to the queue, the event controller, known as the `AI Controller` the AI controller
has several responsibilities such as grabbing and un-grabbing the mouse, simulate key touches for player movement, stop
all active events if the user presses the kill-switch (button),
and add or remove commands to a command stack. As of now, the controller doesn't do much except simulating key touches
and listening for the kill switch.

### Simulating keyboard touches
Simulating key touches has been a difficult process due to the lack of documentation on all of the Minecraft sources.
Fortunately, it is possible to simulate keystrokes through a virtual key using three libraries from the Minecraft game:

`import net.minecraft.client.option.KeyBinding;`

`import net.minecraft.client.util.InputUtil;`

`import net.minecraft.client.util.InputUtil.Key;`

First, we will create a virtual key called `fakeKey`. This virtual key will serve as a universal key that can mimic all
key codes that exist within the game. In this example, we will simulate the "w - Move Forward" key. 

**But what is the key code?**
Luckily, the key code can be found in one of the Minecraft libraries I listed above: `InputUtil.Key`.

If you look in thhe library, we see that the 'w' key is defined as `public static final int GLFW_KEY_W = 87;`. In other
words, 'w' has a key code of 87.

Next, define `fakeKey` as a type of `Key` and assign it the key code of 87:

`Key fakeKey = InputUtil.fromKeyCode(87, 0);`

Now that the virtual key has been assigned the 'w' key, all we have to do is activate it:

`KeyBinding.setKeyPressed(fakeKey, true);`

The code above tricks the Minecraft game into thinking that the user pressed the 'w' key and will cause the
player to move forward. Below is a video example of the code working in game.

[Example of virtual key touch](https://youtu.be/YFFNZ-IxyVY)

## Creating Custom Commands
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
## Utilities
### Adding Key Binds
Key Binds are added first by defining a new type of `KeyBind`. In this example, I have defined a new key, `Stop`.

`

    KeyBinding stop = new KeyBinding("Stop",
                    InputUtil.Type.KEYSYM,
                    GLFW.GLFW_KEY_RIGHT_BRACKET,
                    "Euphonium");
`

The `KeyBinding` class takes four parameters: `Key Name`, `Input Type`, `Key Code`, `Key Family Group Name`.

As seen above, we create a new type of key called `Stop` that is activated by `]` and part of the `Euphonium` group.

Finally, we have to register the new Key Bind to the game options. Luckily, Minecraft has a simple way to
register key binds by using the `KeyBindingHelper` class as seen below.
`

    // imports
    
    public class KeyRegister {
        public static KeyBinding stop;
        public static KeyBinding resume;
        
        public static void registerKeys() {
            stop = KeyBindingHelper.registerKeyBinding(Stop.stop);
	    }
    }
`
![Custom Key Bind](Custom%20Command.PNG)
![meh](Walk%20Test.gif)
