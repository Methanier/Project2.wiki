JSON is a powerful tool we can use to create easy to read text files for a project. JSON stands for JavaScrit Object Notation. It can take a pure data class (one without functions just member variables) and turn it into a string. This string can then be saved to a file, or transmitted over the web. This allows for quicker updating of data within a game, as you are not reliant on your editor to change data values, which can come in handy when dealing with large data sets.

In this I'll be covering how to use JSON within the Unity editor. For this example I'll be using a simple PlayInfo data class that stores some basic information about the player, and then saving that information to a text file. Below is the code for the PlayInfo class.

<pre><code> 
