# Minestuck Modification Guide
This is a guide for creating your own fork of Minestuck to edit the amount and functions of the gates.

## Step 0: Make sure you have the proper tools!
This step should be pretty easy, make sure you have JDK 21 installed as your primary Java installation (running `java --version` in a terminal should show `java 21.0.12.1`). Having JRE 25 or 27 will cause issues when compiling later!

**Some things to be noted:** This guide does not cover making a GitHub fork, only downloading and compiling the Minestuck source code into a `.jar` file which can then be shared as needed. Additionally, it's best if you have some Java knowledge (or can easily read and understand code). 

## Step 1: Clone the Minestuck GitHub repo
The first step to making a fork of Minestuck is to, well, clone Minestuck! Go to the [official GitHub repo](https://github.com/lunar-sway/minestuck) and click the green "Code" dropdown button, then click on "Download ZIP" and wait for the files to download! Afterwards, extract the zip file and open the folder in a code editor. I personally use VSCodium, but use whichever works best for you!

## Step 2: Edit the gate files
Once you have the Minestuck folder open in a code editor, navigate to `src/main/java/com/mraof/minestuck`. There will be a lot inside of here, but do not fret! The only files you need to edit are located in `/world/GateHandler.java` and `/entry/EntryProcess.java`! First, open the `GateHandler.java` file and get yourself familiar with the structure. There are three main things to be aware of within this file.

### The `GateHandler` Class
Inside of the file, you will see a line that says `public class GateHandler`. Inside of this section are functions that relate to what the gates should do upon going through one. If you don't know what these should do, look at the nearby `findPosNearLandGate(ServerLevel level)`, `findServerSecondGate(ServerLevel level)`, and `findServerLandGate(ServerLevel level)` functions. These are all base functions tied to the gates already in Minestuck (those being the First Gate, Second Gate, and Land Gate respectively). You can find code that will be useful in creating your own function for a gate.

### The `GATE_HEIGHT` Variables
Near the top of the `GateHandler` class are the `GATE_HEIGHT_1` and `GATE_HEIGHT_2` variables. Though creating more is not *strictly* required, it is recommended as to keep in line with the code that already exists. All variables *before* the last within the line use a comma, while the last must end with a semicolon. There's even a handy comment next to the variables for gate heights up to the Seventh Gate!

### The `Type` Enum
Near the bottom of the file is a `Type` enum that has definitions for types inside of it. It, by default, contains these three types:
```java
GATE_1(false, world -> new BlockPos(0, GATE_HEIGHT_1, 0), GateHandler::findPosNearLandGate),
GATE_2(true, world -> new BlockPos(0, GATE_HEIGHT_2, 0), GateHandler::findClientLandGate),
LAND_GATE(true, LandGatePlacement::findLandGatePos, GateHandler::findServerSecondGate);
```
The first input is a boolean for whether or not it is a Destination Gate, one which brings you outside of your land. The second input is a position for the gate to appear at, with the Land Gate being set to appear with a structure. The last input is for the function to run when entering the gate.

Once you have gotten familiar with those three sections of the code, you may edit to your heart's content. I won't continue into anything further, as this is the point where it's up to you to decide what to add in.

## Step 3: Edit the gate spawns
Inside of the next mentioned file, `EntryProcess.java`, there is a section at the *very* bottom for defining where gates should be spawned. By default, it only contains this:
```java
GateBlock.placeGate(level, new BlockPos(0, GateHandler.GATE_HEIGHT_1, 0), GateHandler.Type.GATE_1, 0);
GateBlock.placeGate(level, new BlockPos(0, GateHandler.GATE_HEIGHT_2, 0), GateHandler.Type.GATE_2, 0);
```
The Land Gate is noticably missing from this, but that is to be expected as it spawns with a structure rather than at a set position within the land. It's safe to copy these and replace both the positions within `new BlockPos(...)` and the types from `GateHandler.Type.GATE_#` for your own gates, unless they are also meant to spawn with a structure. Unfortunately, I have not experimented with that, but by looking through nearby code within the file you should be able to find mostly everything you need to do the same.

## Step 4: Compile (or test) the modifications
You currently have no way of knowing whether or not any of the code you just wrote will actually work! Go to the root directory of the project (the one that you start in upon opening the extracted zip file) inside of your terminal. To open a Minecraft client for testing, you can run `gradlew runClient`. Alternatively, if you want to compile it into a .jar file and send it off or use it in a modpack, you may run `gradlew build`. The resulting .jar file will be located in `/build/libs`. Simply copy that to your mods folder and you're set!