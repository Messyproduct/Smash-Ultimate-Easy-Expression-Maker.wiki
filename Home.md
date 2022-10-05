Welcome to the Smash Ultimate Easy Expression Maker wiki! This page will give you all the info you need to use this tool for your mods. It doesn't take much time to set up but it is required for the tool to output the correct results.

If you are a visual person, there is a video tutorial, do note that the video will not cover everything so it is still recommended that you read this guide in its entirety first:
[Supplemental Video Tutorial](https://youtu.be/HT9hWuPSbuA)

## Preface
This tool is designed to be as user friendly as possible. That being said, this guide will function based on the assumption that you already know how to use Blender. This wiki will be discussing `Vertex Groups` and `Shape Keys`. If you don't know what those are or how to use them I strongly suggest watching a tutorial.

This tutorial will also work under the assumption that you know the general way smash face meshes are organized, and ideally you have already completed your first model import with expressions done manually

This tool is designed to work for mouth and eye VIS Meshes only. Other vis meshes like Arsene's Hands, Little Mac's Bandages, or King K. Rool's stomach, are not actively supported. If you are clever you may be able use this tool for it but that will not be covered in this guide

This tool is for **Shape Keys Only** This tool will not magically smooth already separated meshes. If your model has facial bones however they can be converted into shape keys by doing the following:

![converting pose to shape key](https://i.imgur.com/DLqIlwi.png)

Lastly, this tool is made with 95% of the Smash roster in mind. Some characters have unique setups for their face expression meshes (e.g. Ryu's Blink Meshes), and programming proper behavior for them all would be a monumental task. If you are clever enough though this tool can likely be used, but again that will not be covered.

## Setup
This tool requires a little bit of setup to get working properly. Once this is setup, the Expression creation should be a breeze. Make sure you have the tool installed by following the instructions on the [readme page](https://github.com/Messyproduct/Smash-Ultimate-Expression-Maker#readme).

### Vertex Groups
The Tool Requires 3 Vertex Groups, they are:
* Eye Group (Represented by Blue)
* Mouth Group (Represented by Red)
* Base Group (Represented by White)

These groups can be named anything, just remember what you called them, it will be needed for a later step

![Shantae Character Example](https://i.imgur.com/K439DUU.png)

For an example the way I would split this character is like so:

![Character Split into Vertex groups]( https://i.imgur.com/YRLiltX.png)

Note that in the example the BaseFace (white) vertex group completely surrounds both the mouth (red) and eye (blue) groups. 

This add-on only functions for expressions with a split eye and mouth mesh. These vertex groups must be separated by at least one row of faces in the base face vertex group. The `base face vertex group (white)` should completely surround both the `eye vertex group (blue)` and the `mouth vertex group (red)`.

If a vertex is in both the mouth vertex group **AND** eye vertex group, your results will not be stellar

<br>

### Objects
This section is pretty self-explanatory and brief. It is important that your Target Face mesh does not share any name with any other object e.g. `Face`, `Face.001`, `Face.002`, etc...

I also recommend putting your source face mesh in its own collection beforehand. This can be done by selecting the face mesh and pressing keyboard key `M`. I named my collection Expressions, but yours can be anything. This is just to aid in organization after all your expressions are generated.

### Shape Keys
This will probably be the most time consuming part of the setup.
It is advisable to make a backup of your face mesh before starting this process

The tool is very specific on what it needs to work so the following are the rules:

* Each shape key **MUST** be how you want it at max `1.000` value, if you want it at a lower value make a new shape key from mix
* Your shape keys **MUST** be relative (check box activated in bottom right)
* Each set of shape keys **MUST** be separated e.g. if a character has both `Pattern A Eyes` *and* `Pattern A Mouth` Expressions they must be in 2 separate shape keys
* Your Basis Shape **MUST** be the **first** shape key in the list, this will be used for smoothing and preserving normals
* **ONLY** include shape keys that you want to make an expression with, the shape keys you used to initially make the expressions should be deleted (except basis shape) to avoid potential problems
* Each shape key **MUST** be named appropriately, this means:
  * **No** Duplicate shape key names (e.g. `Pattern A Eyes` and `Pattern A Eyes.001`)
  * Following these guidelines: [Additional Shape Key Naming Rules](https://github.com/Messyproduct/Smash-Ultimate-Easy-Expression-Maker/wiki/Additional-Shape-Key-Naming-Rules)

If you are any way confused about the naming requirements for shape keys so long as the *Eye Keys* contain the word `EYE` and the *mouth Keys* the word `MOUTH` you should be okay. I chose this scheme to make it so if you like you can copy and paste the exact smash expression names into the shape key for instant importing, however you can always rename them later.

The rest shouldn't matter, you can have your shape keys muted or off altogether, so long as they abide by these rules you should be fine

If you followed these rules this far, your shape keys should be organized something like this:

![Shape Keys finished](https://i.imgur.com/1VO21un.png)

That is the end of the setup section, it does not take long but it is specific so if you are encountering problems please reread this section before making a GitHub Issue

## User Interface
Now we will get into the add-on usage section. The Easy Expression Maker is Located in `3d Viewport > Ultimate > Easy Expression Maker` Below is what the prompt looks like fully filled with data:

![Easy Expression Maker UI filled](https://i.imgur.com/oGZcH3H.png)

Please note that these data values vary from each model/workspace and these are only my particular values, you will likely have different ones

### Data Fields
I'll now go over each field and what it means:
| Field               | Accepted Values                                   | Description                                                                                                                                                                |
|:-------------------:|:---------------------------------------------------------:|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Split Target        | Objects Currently Loaded in the Scene                     | The face mesh that contains all of your shape keys                                                                                                                 |
| Eye Vertex Group    | Vertex Groups of the Split Target                         | The eye group that you defined in an earlier step                                                                                                                  |
| Mouth Vertex Group  | Vertex Groups of the Split Target                         | The mouth group that you defined in an earlier step                                                                                                                |
| Basis Shape Key     | Vertex Groups of the Split Target                         | The base face group that you defined in an earlier step                                                                                                            |   
| Basis Shape         | Shape Keys of the Split Target                             | The default shape key of your face mesh (used for smoothing and preserving face normals)                                                                           |                                                                                                                                                   |
| Smooth Mode         | Smooth Border,<br>  Connected Edges Only,<br>  Do Nothing | Smooths border to hide seams (see left diagram below),<br>  Connect edges to base only,<br> no smoothing,  Leaves edges where they are, they may not connect       |
| Eye Smooth Factor   | Decimal Number from 0.00 to 1.00                          | The rate at which the eye meshes are smoothed  (see right diagram below)                                                                                           |
| Eye Smooth Steps    | Integer greater than 0                                    | How many vertices the eye smoothing will occur over  (see left diagram below)                                                                                      |
| Mouth Smooth Factor | Decimal Number from 0.00 to 1.00                          | The rate at which the mouth meshes are smoothed  (see right diagram below)                                                                                         |
| Mouth Smooth Steps  | Integer greater than 0                                    | How many vertices the mouth smoothing will occur over  (see left diagram below)                                                                                    |
| Clean-up Mode       | Full Clean,<br>  Partial Clean,<br>  No Clean             | Removes all shape keys after generation,<br>  removes all shape keys except for basis and active shape key,<br> deletes nothing,  (must be manually removed later) |
| Batch Convert All   | On or Off                                                 | Will create every mesh all at once if on, will create only active shape key mesh if off                                                                            |
| Make Base Face      | On or Off                                                 | Creates the Base face if turned on                                                                                                                                 |
| Verbose Logging     | On or Off                                                 | Makes the Python Log more detailed, useful for bugfixing/troubleshooting       

<br>

### Smoothing Algorithm (Skip if you don't like math)

![Diagram](https://i.imgur.com/TcLMb5h.png)

<br>

These diagrams are just for those who are curious, feel free to disregard the math, if I were you I'd try the default values first than tweak them very slightly, or try some of my values I have used before in the table below:


| Polygon Amount | Steps | Factor |
|:--------------:|:-----:|:------:|
|       Hi       | 4     | 0.2    |
|       Mid      | 3     | 0.3    |
|       Low      | 2     | 0.4    |

<br>

To state the algorithm in a human readable format, if the smooth value was `.3` aka `30%` and the step value was `4`

    Step 1: The first set of vertices would be smoothed to the basis at:

    100% = 100% of basis shape


    Step 2: The second set of vertices would be smoothed at:
    
    100% - (30% * 60% * 90%) = 83.8% of basis shape


    Step 3: The Third set of vertices would be smoothed at:
    
    100% - (60% * 90%) = 46% of basis shape


    Step 4: The Fourth set of vertices would be smoothed at:
    
    100% - (90%) =  10% of basis shape

The purpose of this algorithm is to smooth the vertices in a rounded way to make the transition less noticeable. Its okay if you don't understand the math in play here, just try the default values and tweak them slightly if you aren't happy with the smoothing.

<br>

### Generation

Fill in all the fields with the appropriate data, make the target object the active selected object, and press go and within a few seconds all your meshes will be generated

<br>

![Finished Expressions](https://i.imgur.com/N9UyMB7.png)


If you are having trouble navigating the UI, take a look at the demo video below, it should demonstrate the usage

[video link](https://www.youtube.com/watch?v=AJ_eNFuuSTw)


### Tips
I recommend first trying your luck at generating one mesh before you do the full batch. This will give you the opportunity to tweak the smoothing steps without committing to the whole batch.
Also be careful if you have a lower end machine, I don't know how well batch creation will perform without a beefy processor.

Your best bet is to get one mesh of each looking the way you want it with single creation then move onto the batch when you are confident the smooth factor and steps are good. It takes a little trial and error to find the sweet spot for your specific model

## Closing Thoughts
If there is anything unclear in this tutorial please let me know, my goal is to make this tool accessible to everyone, and that includes the documentation

I really hope the modders in this community get a lot of use out of this tool. No need to credit me for anything, just keep making awesome things!
