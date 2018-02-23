JSON is a powerful tool we can use to create easy to read text files for a project. JSON stands for JavaScrit Object Notation. It can take a pure data class (one without functions just member variables) and turn it into a string. This string can then be saved to a file, or transmitted over the web. This allows for quicker updating of data within a game, as you are not reliant on your editor to change data values, which can come in handy when dealing with large data sets.

In this I'll be covering how to use JSON within the Unity editor. For this example I'll be using a simple PlayInfo data class that stores some basic information about the player, and then saving that information to a text file. Below is the code for the PlayInfo class.

<pre><code>

using System;
using UnityEngine;

[Serializable]
public class PlayInfo {

    public string playerName;
    public int playerExperience;
    public float playerHealth;
}</code></pre>

Notice the class only holds variables, I also add the **[Serializable]** tag so that the class will show up in unity's inspector when added to the GameManager code which is below.

<pre><code>

using System.Collections;
using System.Collections.Generic;
using System.IO;
using UnityEngine;

public class GameManager : MonoBehaviour {

    public static GameManager instance { get; private set; }

    private string filePath;

    [Header("Player Info")]
    public PlayInfo playerInfo;

    private void Awake()
    {
        if(instance == null)
        {
            instance = this;
            DontDestroyOnLoad(gameObject);
        }
        else
        {
            Destroy(gameObject);
        }

        filePath = Application.persistentDataPath + "/" + Application.productName + "gameInfo.txt";
    }

    private void Update()
    {
        if(Input.GetKey(KeyCode.S))
        {
            Debug.Log("save");
            SaveInfo();
        }
        if(Input.GetKey(KeyCode.L))
        {
            Debug.Log("load");
            LoadInfo();
        }
    }

    public void SaveInfo()
    {
        string infoJSON = JsonUtility.ToJson(playerInfo);

        File.WriteAllText(filePath, infoJSON);
    }

    public void LoadInfo()
    {
        string infoJSON = File.ReadAllText(filePath);

        playerInfo = JsonUtility.FromJson<PlayInfo>(infoJSON);
    }
}</code></pre>

The first thing to note, there is a public **PlayInfo** variable named **playerInfo** here, what this will do is in Unity's inspector, it'll have a drop down on this script that shows the variables associated with **PlayInfo**. Here To show functionality I set the initial value of playerName to Charles, playerExperience to 1000 and playerHealth to 10. Then when I hit the **S** key while the game runs, it'll call the **SaveInfo()** function.

In the Save info Function you'll notice the **string** variable **infoJSON** what follows is what makes using JSON with Unity so easy. The **JsonUtility** has a few functions with it that makes working with JSON files very simple. In the line I call the **ToJson** function and pass in the object I want to turn into a JSON obeject which in this case is **playerInfo**. I then call the **File.WriteAllText()** method to write the JSON information to a file indicated by **filepath**. The output of this file would look like the following.

<pre><code>
{"playerName":"Charles","playerExperience":1000,"playerHealth":10.0}
</code></pre>

That is a very easy to read text file that can be changed outside of the Unity Engine. If I were to go change the values within this file call the load function, it would then place the new values into the playerInfo variable. The values of this are immense. It can make it easier to update your game, if all of you games data is saved in data classes, and you can just update those data classes with new JSON files, then it saves you having to re-build your game.
