If you are here, you made it through the learning process of the Lua language! Keep in mind, this section assumes that you know basic Lua. If you need to freshen up, look back onto the Beginner tutorials!
 
Here, we will learn **how to make a PewPew Live Custom Level**

### GETTING STARTED

So in order to begin making a level, you will need to visit a couple of links.
 
https://github.com/jyaif/ppl-utils <--- This link right here will take you to the files you need to make your level! Scroll down to **Getting Started** and follow the directions!

https://jyaif.github.io/ppl-utils/ <--- This link right here is the PewPew Live API. That means, many important functions and items that are needed to make your level are found on this site!

**Also, make sure you have a text editor to make your code in! If you need help with this, go to the discord and ask about it in #technical-discuss!**

### PEWPEW LIVE API - FUNCTIONS

Before we begin in our first steps to making a level, it is crucial to understand the PewPew Live API.

**Let's take a look...**

![PewPew Live API Functions](https://i.imgur.com/cudNZOp.png)

These are some of the functions that you will be using in PewPew Live! I suggest giving it a lookover, and try to see what it all means! Whenever you use a function in PewPew's library (API), you MUST put `pewpew.` infront of it! 

So you see, `print(String str)` would be typed in your code as `pewpew.print(String str)`. The black boxes with green text (things like `String`, `Int`, etc) tell you what kind of data the function uses, and what type of function it is! Don't worry too much about the type of function, focus mainly on the data that the functions take in, like `Int` and `String`.

### PEWPEW LIVE API - FMATH

**Another main part of the API is the Fmath library!**

![PewPew Live API Fmath](https://i.imgur.com/S3KoZf8.png)

These are more functions in PewPew Live, but slightly different. To use these functions, you MUST put `fmath.` infront of it!

So `sqrt(FixedPoint x)` would be typed in your code as `fmath.sqrt(FixedPoint x)`. Now, what exactly is `FixedPoint`?

`FixedPoint` refers to a specific kind of **number** in PewPew levels. We just call them fixed point numbers. They are strange, but don't worry, you'll get the hang of them! You really only use fixed point numbers when dealing with location and size. But don't worry, fixed point numbers and normal numbers are the same!

...For the most part. See, you write a normal number as `n`, and fixed point numbers are written as `nfx`. Fixed point numbers are put in the code by putting `fx` after your number! So you have numbers like `1, 2, 3`. But in fixed point numbers, they would be `1fx, 2fx, 3fx`. And so on!

Another main difference I should note is their decimals! It's a little strange, and I won't go into too much detail, but `2.6fx` does not exist. The number `2.5` is written as `2.2048fx`. It's strange, I know! And there is a specific and good reason for this! But for now, don't worry too much about decimals. If you need to use a number that isn't a full number, stick with fractions! Like instead of writing `2.2048fx`, write `5fx/2fx`! See? Much better! **Just remember that these fixed point numbers are mostly used for location and size!** In later examples we will see exactly how they are used!

### PEWPEW LIVE API - ENUMS

**The last main part that I need to cover is the Enums section of the API**

![PewPew Live API Enums](https://i.imgur.com/6iA5ayl.png)

So what is an `Enum`? `Enum` stands for *Enumerator*, and is just a fancy way of talking about a list of items and properties. So here is the list of enemies and the properties of enemies, AKA the `Enums`, that a person can access and use. Again, you need to put `pewpew.` infront of these when you use them. A quick example of a reference to a specific enemy would be `pewpew.MotherShipType.THREE_CORNERS`. This piece of code references the pink triangles (motherships) that you see in Eskiv.

**We will go into detail on how to use Enums in specific ways, but for now, that is the general briefing on how to read the PewPew Live API!**