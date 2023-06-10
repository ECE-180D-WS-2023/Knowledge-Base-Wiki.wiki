# <p>Keaton Smith March 22, 2023</p>
<p>Basic Game Development in Unity</p>
<p>Introduction:</p>
<p>Unity is a free, industry proven cross-platform game engine whose powerful 3d-modeling software makes game development simple. With its user-friendly editor, you can create professional looking games easily, regardless of your level of experience or genre of interest. This article will familiarize you with the Unity editor and teach you the basic skills you need to start making your own game. For more information on each section, refer to the appendix or references.</p>
<p>Table of Contents:</p>
<ol>
<li><a href="#_page0_x72.00_y407.89">Downloads</a></li>
<li><a href="#_page0_x72.00_y455.55">Unity Editor: UI</a></li>
<li><a href="#_page3_x72.00_y279.34">GameObjects and Components</a>:</li>
<li><a href="#_page5_x72.00_y320.54">Lighting</a></li>
<li><a href="#_page5_x72.00_y530.97">Music</a></li>
<li><a href="#_page6_x72.00_y173.82">User-Input</a></li>
<li><a href="#_page6_x72.00_y669.40">Collisions</a></li>
<li><a href="#_page6_x72.00_y669.40">Scripting</a></li>
<li><a href="#_page7_x72.00_y654.23">Rendering</a></li>
<li><a href="#_page8_x72.00_y101.09">References</a></li>
<li><a href="#_page8_x72.00_y512.36">Appendix</a></li>
<li>Downloads</li>
</ol>
<p><a name="_page0_x72.00_y407.89"></a><strong>Download <a href="https://unity.com/download">Unity**</a></strong>, <a href="https://visualstudio.microsoft.com/downloads/">Microsoft Visual Studio</a> or <a href="https://sourceforge.net/projects/atom.mirror/">Atom</a>, <a href="https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170">libraries</a> for C# and <a href="https://www.win-rar.com/download.html?&L=0">Winrar</a> to unzip files.</p>
<ol start="2">
<li>Unity<a name="_page0_x72.00_y455.55"></a> Editor UI</li>
</ol>
<p>This section covers the basic modules within the editor including: Hierarchy Menu, Inspector, Assets, Navigating the Scene and Game Window, Pause/Play, Console and more.</p>
<ol>
<li><strong>Hierarchy Menu</strong></li>
</ol>
<p>The Hierarchy window can be found on the left side of the Unity editor and contains all of the scenes and GameObjects that make up your project. GameObjects are organized into a tree structure, with parent GameObjects listed above their children.<img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.001.jpeg" alt=""> This feature makes it easy to create, delete, and rename GameObjects, or change their child-parent relationships.</p>
<p>Right click in the empty space to add a new scene or GameObject such as a light source, camera, or 3d shape. You can also create an Empty object and attach a script to it if you want to program some logic within the scene.</p>
<ol start="2">
<li><strong>Inspector<img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.002.jpeg" alt=""><img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.003.jpeg" alt=""></strong></li>
</ol>
<p>The Inspector window can be found on the right side of the Unity editor whenever you select a GameObject from the Hierarchy window or an Asset from your assets folder.</p>
<p>This is where you can manipulate various properties of - and add components to - your GameObject or asset. Components such as scripts and renderers can be used to manipulate the behavior or appearance of your GameObject.</p>
<ol start="3">
<li><strong>Assets</strong></li>
</ol>
<p>Go to <strong>Project &gt; Assets</strong> as shown to see all of the assets in your project including textures, audio files, models, scripts, and prefabs. To create a new material or other asset, right click in the empty space and select your desired asset type.</p>
<ol start="4">
<li><strong>Scenes</strong></li>
</ol>
<p>Scenes are like different levels in a game. Each has its own set of GameObjects and assets. Use multiple scenes to add depth to your game and expedite its development.</p>
<p>To add a new scene to your project <strong>click <em>File &gt; New Scene</em></strong>. Rename the scene and save it to the Assets folder of your project by clicking <em><strong>File &gt; Save Scene</strong></em>.</p>
<p>To transition from one scene to another you can use the <strong>SceneManger</strong> like so:</p>
<ol>
<li>Navigate to <em><strong>File &gt; Build Settings</strong></em>.</li>
<li>Click “<strong>Add Open Scenes</strong>” to add all of the scenes in your project to the build list.</li>
<li>Specify the starting scene by clicking on it in the build list and then clicking “**Set as Start Scene.**”</li>
<li><strong>Transition from one scene to the scene named “EndScreen” as shown</strong>:</li>
</ol>
<p><em>using UnityEngine.SceneManagement; SceneManager.LoadScene(“EndScreen”);</em></p>
<p><strong>Scene and Game Window</strong></p>
<p>The Scene and Game displays are used to develop and playtest your game. You can toggle between the two views in the top left of the window as shown below.<img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.004.jpeg" alt=""></p>
<p>Game View</p>
<p>Scene View<img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.005.jpeg" alt=""></p>
<p>The scene view is used to navigate your player environment and is where you can design prefabs and transform objects within your scene. Use the tools from the menu on the left to transform objects. To change your point of view use the orientation buttons in the upper-right or left click+drag with the <em>hand</em> tool.</p>
<ol start="5">
<li><strong>Pause and Play</strong></li>
</ol>
<p>To start your game, click the play button at the top-center part of the screen. The button to the right of the pause button will make the game step forward by one frame (if the game is already running and paused).</p>
<ol start="6">
<li><strong>Console<img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.006.jpeg" alt=""><img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.007.jpeg" alt=""></strong></li>
</ol>
<p>Select “Console” at the bottom of the Unity editor to see warnings, compiler errors and debug logs related to your scripts.</p>
<p>This window is highly useful for debugging purposes. To write to the console in your code use:<img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.008.jpeg" alt=""></p>
<p>&gt; <strong>Debug.Log(“Your message goes here.”);</strong></p>
<p>In the above picture you can see the warning: “...Assets\Spawner.cs(19,11): …”. This gives you the particular script, line (19), and character index (11), to which the warning refers.</p>
<p><a name="_page3_x72.00_y279.34"></a>3. GameObjects and Components</p>
<p>This section will cover the basics of creating objects, materials, and prefabs with a demonstration.</p>
In Unity Engine, GameObjects are the fundamental building blocks that comprise every object or item in a game. Initially, a GameObject is empty with only a name and a position in the scene space. However, the GameObject class is highly versatile as different components can be added that wildly change the GameObjects functionality. For example, you can add a Mesh Filter and Mesh render component, which gives the GameObject a 3D shape and renders it. From here you could assign a Material, to give the object a certain material. If you want to detect collisions with the object, you can add a box collider component. There are also components that make the object a camera or a light source or a camera or a text box. One key component that you can assign is a script. By assigning a script to the object, you can make a script that manipulates the object or even the whole scene itself. This is just a sampling of the many components you can add to GameObjects.
<ol>
<li><strong>Prefabs</strong></li>
</ol>
<p>Prefabs are like copies of GameObjects that you can create in your asset folder. Below you can see an example of a square target prefab with an indicator at the top.</p>
<p>To create this:</p>
<ol>
<li>Right click in the Hierarchy window and select <em><strong>3D Object &gt; Cube</strong></em></li>
<li>In the Inspector window change the x, y and z scale to 0.4 in the Transform component.</li>
<li>Right click in the Assets window and select <em><strong>Create &gt; Material</strong></em></li>
<li>Select the Material in the Assets window and find Main Maps in the Inspector.</li>
<li>Find Albedo and click on the white color to change the Material’s color as shown:</li>
<li>Create a second material but with the color orange instead of gray.<img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.009.jpeg" alt=""></li>
<li>Right click on the GameObject &gt; 3D Object &gt; Cube. This will create a child GameObject of the original cube. Repeat so that you have three total cubes (two of which are child objects of the original).</li>
<li>Select each child cube and drag the orange material into the Inspector window.</li>
<li>Resize the two new objects using the Transform component in the Inspector or the Transform Tool in the Scene view to recreate the above prefab. Click and drag on one of the (red or green) <img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.010.jpeg" alt=""><strong>arrows to translate the position</strong> of the object or click and drag on one of the (red or green) <strong>squares to resize the object</strong>.</li>
<li>Click and drag the original GameObject from the Hierarchy window into the Assets window to create a prefab automatically.</li>
<li><strong>Player Environment<img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.011.jpeg" alt=""></strong></li>
</ol>
<p>To create a box for the player to exist in, add a new GameObject cube to your scene. Navigate to the Inspector window and increase the scale of the cube. Add a material to the cube and select Particles/Standard Surface as the shader. Finally, <strong>check the “Two Sided” box under “Main Options.”</strong> This will effectively hollow the cube to serve as your player space. The Inspector window can be seen below.</p>
<ol start="4">
<li>Lighting<img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.012.jpeg" alt=""><img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.013.jpeg" alt=""></li>
</ol>
<p><a name="_page5_x72.00_y320.54"></a>To set up your light right click in the Hierarchy window and select “Light”. Select Point Light or other source type. You can alter intensity and color among other parameters in the Inspector window as shown:</p>
<ol start="5">
<li>Music</li>
<li><a name="_page5_x72.00_y530.97"></a>Add your audio sample to the Assets folder via drag and drop.</li>
<li>Right click and select <em><strong>Audio &gt; Audio Source</strong></em> in the Hierarchy window.</li>
<li>Drag the Audio Source to your GameObject in the Inspector window.</li>
</ol>
<p>To play the audio source use:</p>
<p><em>using System;</em></p>
<p><em>public AudioSource audioSource; // in your MonoBehaviour derived class</em></p>
<p><em>audioSource = GameObject.Find(“AudioObject”).GetComponent<AudioSource>(); // in void Start() {}</em></p>
<p><em>audioSource.Play();</em></p>
<p><a name="_page6_x72.00_y173.82"></a>6. Reading User-Input</p>
<p>This section will show some basic ways in which we can get user-generated data at runtime to allow players to interact with our game. Some methods include:</p>
<ul>
<li>Keystrokes</li>
<li>Mouse Clicks</li>
<li>Speech Recognition</li>
</ul>
<p>Install the new Unity input system like so:<img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.014.jpeg" alt=""></p>
<ol>
<li>Navigate to <em><strong>Window &gt; Package Manager &gt; Packages*: In *Project &gt; Unity Registry</strong></em></li>
<li>Scroll down until you see “<strong>Input System</strong>.”</li>
<li>Click Input System and then <strong>click Install</strong> in the bottom right.</li>
<li><strong>Save your project and restart the Unity editor.</strong></li>
</ol>
<p>Now you can check for a user’s keyboard inputs as shown in the script below.</p>
<p><em>For more information on user-inputs refer to the Appendix or References.</em></p>
<ol start="7">
<li>Collisions</li>
</ol>
<p><a name="_page6_x72.00_y669.40"></a>Triggers are a useful way to create an interactive experience for players. They allow us to make one event trigger another. In the following example I used the passing of a moving target through a collision region to change the object’s color.</p>
<p>First, <strong>add a box collider component to your GameObject and click the “Is Trigger” box</strong>. A<strong>dd a script component to this trigger object<img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.015.jpeg" alt=""></strong> which will check if other objects pass through it.</p>
<p>Note:</p>
<ol>
<li><strong>At least one of the two objects must have a Rigidbody component.</strong></li>
<li><strong>Both objects must have a box collider component.</strong></li>
<li><strong>Only the trigger box should have Is Trigger checked.<img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.016.jpeg" alt=""></strong></li>
</ol>
<p>Make the box collider static in the inspector window so that it will not interact physically with other objects.</p>
<p>Use the following three built-in “OnTrigger” functions:</p>
<p><em>Void OnTriggerEnter (Collider other) { // you code goes here} [Runs once when the target enters] Void OnTriggerStay (Collider other) { // you code goes here} [Runs once per frame while inside] Void OnTriggerExit( Collider other) { // you code goes here} [Runs once upon target exiting]</em></p>
<p><em>See the Collisions section in the Appendix for an example.</em></p>
<ol start="8">
<li>Scripting</li>

Scripts play a crucial role in Unity Game Development as they enable you to implement various functionalities ranging from user interfaces to core game logic. Similar to additional components for GameObjects, scripts provide a means to extend the functionality of GameObjects beyond what is offered by the default components in the Add Component menu.

Programming with Unity is primarily done with CSharp scripts. Many students will be familiar with C++ but there are important, and useful, differences between the two languages. C# and C++ share object-oriented programing traits such as encapsulation, data hiding, inheritance, and polymorphism. The two languages differ when it comes to multiple inheritance, data type conversion, and memory management 

Differences: 

Multiple Inheritance 
In C#, base un-implemented classes are called interfaces. These allow you to later define abstract classes to more granularly define what you want a specific class member to do. 

Data Type Conversion 
C# does not allow implicit type conversion that results in loss of precision. To do this, you must explicitly convert data types. 

Memory Management 
C# addresses the common woe of memory management by automatically collecting garbage and freeing up resources as needed. Memory leaks are still possible however in the form of “resource leaks” caused by classes using up system resources other than memory. In this instance, controlling the destruction of such objects can be a bit painful, so make sure your code appropriately releases resource-intensive tasks.




When you create a new script from the Add Component menu and open it in a code editor, you'll notice that the script name is accompanied by the class MonoBehaviour. This signifies that the Script component is a subclass of MonoBehaviour. MonoBehavior is a class in Unity that provides the basic functionalities and manipulations that default components can do. In addition, in a new script, there are two empty functions called Start() and Update(). The Start function is invoked once during a scene's loading and can be utilized to initialize the script variable. Update is called once per frame. Update is where you can do real-time manipulation of the game based on things such as the time, game state, or player actions.


Countless different functionalities are provided by C#, Unity, and the Monobehavior class, but only a few useful ones will be discussed. Often in games, you need to be able to obtain and update a GameObjects position in world space. To get a GameObjects position, you can use the keyword transform.position and assign it to a new variable of type Vector3. Similarly, assigning a new position to a GameObject is done by assigning transform.position with new Vector3 with the updated coordinates. Another method is to call transform.translate() which takes a Vector3 as input. This translates the object from its current position by a number of units in each direction specified by the input. 


Sometimes during development, you need to dynamically add new or remove GameObjects to the scene based on player interactions or time. This could be spawning or killing an enemy for example. To do so from within a script, use the Instantiate() function. It takes the name of a Prefab game object, like the one discussed in the Prefab section, as an input, and makes a copy of it. There are also additional arguments that can be used to give it a new position, rotation, or parent. To delete an object, you can call the Destroy() function with the GameObject as the argument.


Another useful scripting functionality is getting access to other GameObjects or components. To get access to a component of the GameObject the script is attached to, you can call GetComponent<name of component>(). This is useful if you want to access or change an object's color, shape, or component along those lines. To get access to another GameObject in the scene, call GameObject.Find("name of object") or GameObject.FindWithTag("name of tag"). If you are accessing multiple game objects with the same tag, use GameObject.FindGameObjectWithTag(“name of tag”), which returns a list of all objects with that tag. This is useful for things like iterating through all enemies in a game to update their positions.


A specific case of this is obtaining a script attached from one GameObject from another script. Often in a game, you might have multiple scripts running and you need to pass variables or manipulate one script from another. First, call GameObject.Find() to get the GameObject the script is attached to. From here, you then call on the GameObject (GameObject Variable).GetComponent<name of script> to get the script and assign it to a type name of the script. From here you can access a variable of the other script by calling the script.(variable name).

To create a new script, right click in the Assets window **> Create > C# Script.** 


Select the appropriate GameObject from the Hierarchy window and drag your script into the Inspector window. 


For example, let's try to manipulate a textbox from a script using all of the above tools. Starting off with a fresh 3D Unity project, add a Canvas game object to your scene by right-clicking the hierarchy menu and clicking **UI>Canvas**.


Then we have to add a text box. To do this right click the hierarchy menu and click **UI>Legacy>Text** and call the game object TextDisplay. 


Next, let's add a second GameObject that's not a child of the canvas by clicking the hierarchy menu and going to Create Empty Game Object. Rename it to TextUpdater by going to the Inspector menu. If done correctly, the hierarchy menu should look like this:

![](https://github.com/ECE-180D-WS-2023/Knowledge-Base-Wiki/blob/main/Images/heirarchy.PNG)    

Now, create two scripts, one called counter and one called TextBox. Drag the counter into the Inspector menu or TextUpdater and TextBox into TextDisplay.

Open the counter in your code editor, and add these lines:


    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;

    public class counter : MonoBehaviour
    {
      public int count=0;
      // Start is called before the first frame update
      void Start()
      {
          count=0;
      }

      // Update is called once per frame
      void Update()
      {
          count++;
      }
    }

This script simply counts up and will be used to fill the text box.

Next, open up TextBox in your editor. First, we need to declare our class variables. Add these lines right above the start() function:

    public Text currentText;
    public string updateText;
    public GameObject TextUpdater;
    counter updater;

currentText is a variable of type Text that holds the text of our box. updateText is a string that holds what the text box should be updated to. TextUpdater is going to be the TextUpdater game object, and updater is the same type as the name of our counter script and will hold the counter script. 

Next in start(), we need to initialize our variables using GameObject.Find() and getComponent<> to locate the correct GameObjects and components:

    void Start()
    {
        //This locates  the textDisplay gameobject and gets text component
        currentText=GameObject.Find("TextDisplay").GetComponent<Text>();
        
        //This locates the textUpdater game object with the counter script and gets the counter script component
        TextUpdater=GameObject.Find("TextUpdater");
        updater=TextUpdater.GetComponent<counter>();

        //This initializes the text box
        currentText.text="NULL";

        //This sets the text to the count variable in the counter counter script
        updateText=updater.count.ToString();
    }

Finally, in Update, we need to update currentText.text with the most recent value of the count variable in counter.To make it interesting, let's try to change the position of the textbox based on the value of the counter. We are going to use transform.Translate() to update the position of the TextDisplay gameObject. We have to define a Vector3 to set how far to move the object. Add these line to Update:

    void Update()
    {
        //get most recent value of count and assign it to the text of the text box
        updateText=updater.count.ToString();
        currentText.text=updateText;
        if(updater.count>100)
        {
            transform.Translate(new Vector3(10f,10f,10f));
        }
    }

If everything was done correctly, when you press play in the Unity Editor you should see this:

![](https://github.com/ECE-180D-WS-2023/Knowledge-Base-Wiki/blob/main/Images/ezgif.com-video-to-gif.gif)

<li>Rendering</li>
</ol>
<p><a name="_page7_x72.00_y654.23"></a>To create an executable file follow these steps:</p>
<ol>
<li>Select the platform you want to build from the platform list under <em>File &gt; Build Settings.</em></li>
<li>Validate the build list.</li>
<li>Configure any build setting requirements for your specific platform and click Build.</li>
<ol>
<li>References</li>
<li>
<li><a name="_page8_x72.00_y101.09"></a><a href="https://docs.unity3d.com/Manual/index.html">Unity Documentation</a>: <a href="https://docs.unity3d.com/Manual/index.html">https://docs.unity3d.com/Manual/index.html</a></li>
<li><a href="https://learn.unity.com/tutorials">Learn Unity Tutorials</a>: <a href="https://learn.unity.com/tutorials">https://learn.unity.com/tutorials</a></li>
<li><a href="https://docs.unity3d.com/ScriptReference/">Unity Scripting Documentation</a>: <a href="https://docs.unity3d.com/ScriptReference/">https://docs.unity3d.com/ScriptReference/</a></p>
<p><a href="https://gamedevbeginner.com/how-to-play-audio-in-unity-with-examples/">How to play audio in Unity (with examples)</a>: <a href="https://gamedevbeginner.com/how-to-play-audio-in-unity-with-examples/">https://gamedevbeginner.com/how-to-play-audio-in-unity-with-examples/</a></p>
<li><a href="https://docs.unity3d.com/560/Documentation/Manual/class-PlayerSettingsSplashScreen.html">Splash</a>: <a href="https://docs.unity3d.com/560/Documentation/Manual/class-PlayerSettingsSplashScreen.html">https://docs.unity3d.com/560/Documentation/Manual/class-PlayerSettingsSplashScreen.html</a></p>
<li><a href="https://www.programiz.com/csharp-programming/basic-input-output#:~:text=In%20C%23%2C%20the%20simplest%20method,also%20included%20in%20Console%20class">C# Basic Input and Output</a>: <a href="https://www.programiz.com/csharp-programming/basic-input-output#:~:text=In%20C%23%2C%20the%">https://www.programiz.com/csharp-programming/basic-input-output#:~:text=In%20C%23%2C%20the%</a> 20simplest%20method,also%20included%20in%20Console%20class</li>
<li><a href="https://www.youtube.com/watch?v=HwT6QyOA80E">Speech recognition Tutorial for Unity3D 5</a>: <a href="https://www.youtube.com/watch?v=HwT6QyOA80E">https://www.youtube.com/watch?v=HwT6QyOA80E</a></li>
<li><a href="https://www.youtube.com/watch?v=CSn0hENOIT0">Mini Unity Tutorial - How To Use TRIGGERS To Do Things</a>: <a href="https://www.youtube.com/watch?v=CSn0hENOIT0">https://www.youtube.com/watch?v=CSn0hENOIT0</a></li>
<li><a href="https://www.youtube.com/watch?v=m0fjrQkaES4">Colliders as Triggers - Unity Official Tutorials</a>: <a href="https://www.youtube.com/watch?v=m0fjrQkaES4">https://www.youtube.com/watch?v=m0fjrQkaES4</a> <a href="https://www.youtube.com/watch?v=gh4k0Q1Pl7E&list=PLT7FCiOIP0K0MvP9qpW-1tz3yqkOJFx2r&index=6">MAKING BEAT SABER IN 10 MIN - Unity Challenge</a>: <a href="https://www.youtube.com/watch?v=gh4k0Q1Pl7E&list=PLT7FCiOIP0K0MvP9qpW-1tz3yqkOJFx2r&in">https://www.youtube.com/watch?v=gh4k0Q1Pl7E&amp;list=PLT7FCiOIP0K0MvP9qpW-1tz3yqkOJFx2r&amp;in</a> dex=6</li>
<li><a href="https://www.youtube.com/watch?v=KlWPedIvwuw">Make Object Transparent in Unity 2022! | 1 Minute Tutorial</a>: <a href="https://www.youtube.com/watch?v=KlWPedIvwuw">https://www.youtube.com/watch?v=KlWPedIvwuw</a></li>
<li><a href="https://www.youtube.com/watch?v=29vyEOgsW8s">How to Add Voice Recognition to Your Game - Unity Tutorial</a>: <a href="https://www.youtube.com/watch?v=29vyEOgsW8s">https://www.youtube.com/watch?v=29vyEOgsW8s</a></li>
<li><a href="https://www.youtube.com/watch?v=0z-6lxL_sS4">How To Use Input.GetKey in Unity&#39;s New Input System | Unity Tutorial</a>: <a href="https://www.youtube.com/watch?v=0z-6lxL%5C_sS4">https://www.youtube.com/watch?v=0z-6lxL\_sS4</a></;i>
<li><a href="https://www.youtube.com/watch?v=rMlcwtoui4I">Input System Interactions Explained | Press, Hold, Tap, SlowTap, MultiTap - Unity</a>: <a href="https://www.youtube.com/watch?v=rMlcwtoui4I">https://www.youtube.com/watch?v=rMlcwtoui4I</a></li>
<li><a href="https://www.youtube.com/watch?v=DMUZfVSYJfs">Input System Action Types Explained | Value, Passthrough, Button - Unity</a>: <a href="https://www.youtube.com/watch?v=DMUZfVSYJfs">https://www.youtube.com/watch?v=DMUZfVSYJfs</a></li>
</ol>
<ol start="10">
<li>Appendix</li>
</ol>
<p><a name="_page8_x72.00_y512.36"></a>Downloads</p>
<p>Unity: <a href="https://unity.com/download">https://unity.com/download</a></p>
<p>Microsoft Visual Studio: <a href="https://visualstudio.microsoft.com/downloads/">https://visualstudio.microsoft.com/downloads/</a></p>
<p>Atom: <a href="https://sourceforge.net/projects/atom.mirror/">https://sourceforge.net/projects/atom.mirror/</a></p>
<p>Libraries: <a href="https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170">https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170 </a>Winrar: <a href="https://www.win-rar.com/download.html?&amp;L=0">https://www.win-rar.com/download.html?&amp;L=0</a></p>
<p>Unity Editor UI</p>
<p><strong>Inspector</strong></p>
<p>To drag assets into the inspector window for a GameObject in the Hierarchy menu, select the GameObject and toggle the lock icon in the top right of the Inspector window. You can also click Add Component to search for a specific one.</p>
<p>You can click the check box on the left of certain components to toggle them on or off. You can also click the arrow to the left of each component to see and modify all parameters related to that component (e.g. in the picture above the Transform component is opened, allowing us to easily modify the position, rotation and scale of the selected GameObject).<img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.017.jpeg" alt=""></p>
<p><strong>Scene View</strong></p>
<p>You can change the point of view by altering the orientation in the upper-right. To interact with the scene (and objects within it), use the tools on the left side of the Scene window. These tools are used primarily to select objects and alter their position, rotation, and scale (size). All of these alterations can be achieved using the Transform tool at the bottom. Hover your cursor over one of the tools to see what type of tool it is; click on it to begin using it.</p>
<p>You can access all of the scenes in your project under <em><strong>Project &gt; Scenes</strong></em> near the Assets folder at the bottom-left of the editor.</p>
<p><strong>Pause and Play</strong></p>
<p>The game is running if the play button is highlighted in blue. Pressing it again will stop the game.</p>
<p>When you press play, the Scene/Game window will automatically switch to the Game window. If you want to see what is happening from a different point of view you can switch back to the Scene view while the game is running.</p>
<p><strong>GameObjects</strong></p>
<p>Duplicate GameObjects from the Hierarchy window to create variations, or delete them after you are satisfied with your prefab (you can always drag your prefab from the assets folder into the Hierarchy window to edit it later).</p>
<p><strong>Layers</strong></p>
<p>You can group GameObjects to manipulate the behaviors of different groups of objects. GameObjects in the scene can be assigned a specific layer using the following steps:</p>
<ol>
<li>Select the object you want to assign a layer to.<img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.018.jpeg" alt=""></li>
<li>In the Inspector window, find the Layer drop-down menu at the top.</li>
<li>Click on the desired layer in the drop-down menu.</li>
</ol>
<p>Note: This can also be done within a script like <a href="#_page12_x72.00_y680.23">this</a>. To add a new layer to your game within the Unity editor find <em><strong>Edit &gt; Project Settings &gt; Tags and Layers</strong></em> and add a custom layer in the drop-down list.</p>
<p>Let’s say you want your player to be able to pass through certain objects but not others. Create a custom layer for all unique GameObjects that have hard boundaries ctrl+click.<img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.019.jpeg" alt=""> Lastly add a script to the player object and make sure that collision is only set for objects in this new layer. In Unity 3d, one way to accomplish this would be to use the UnityEngine Raycasting. Here is an example script that checks if the camera is pointed at an object in the layer.</p>
<p><strong>Tags</strong></p>
<p>Similar to layers, Tags can be assigned to GameObjects to categorize objects within a scene for various scripting applications. Here is an example of how we can use Tags to delete targets in our game. Assign the Tag “targetPrefab” to the Prefab object as shown. Select an existing Tag from the drop down menu at the top, or add a custom Tag as shown below.<img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.020.jpeg" alt=""></p>
<p>Now that we have created the tag for our GameObject we can attach the following script to a box-collider to delete targets when they have passed through the collision region.<img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.021.jpeg" alt=""> The “CompareTag” checks that the “other” object has the “targetPrefab” tag assigned to it and returns true.</p>
<p><em>(Atom code editor shown above)</em></p>
<p>Lighting</p>
<p>There are several lighting types:</p>
<ol>
<li>Directional Light: Emits light in a specific direction, simulating a distant light source like the sun.</li>
<li>Point Light: Emits light in all directions from a single point, which is useful for lighting a scene.</li>
<li>Spotlight: Emits light in a cone shape from a single point.</li>
<li>Area Light: Emits light from a rectangle, simulating a large light source like a window or a projector.</li>
<li>Reflection Probe: These are objects which act like mirrors. This can also be useful for replicating reflective surfaces such as puddles.</li>
<li>Light Probe Group: This is a feature that allows you to effectively produce indirect lighting by capturing other scattered light.</li>
</ol>
<p>Sprites</p>
Sprites are displayed in the game world as 2-D objects. The Sprite editor gives you the ability to cut up large sprite sheets to save space and make your rendering more efficient. To do this, do the following:

1. Select the sprite in the asset viewer menu 
2. Change the sprite mode to “Multiple” 
3. Open the sprite editor, new options should now be available to you 
4. Here you can slice the sprite into multiple sub-sprites that can be used individually. This is particularly useful for animating 2-D characters or objects. 
5. Select the appropriate slice method or manually slice the sprite as you desire

To use the sprites in game, do the following:
1. Create an empty GameObject in the Hierarchy window
2. Add the built in Sprite Renderer or a custom made Sprite Renderer onto the newly created GameObject in the Inspector window
3. Assign the sprite to the GameObject by either dragging a sprite from the Assets folder or directly assign the sprite in the serialized field of the Sprite Renderer component

</ol>
<p>User Input</p>

User input is read via scripts. Unity supports a built-in interface that handles user input with dedicated static properties and call methods. The most common and practical properties and methods: 

Input.anyKey : checks that frame if any key or mouse button is currently pressed down. 
Input.GetKey(“z”) : checks that frame if the “z” key is pressed down. 
Input.GetMouseButtonDown : returns true during the frame in which the player pressed down on the mouse button. 

These are only a few of the supported input methods Unity offers. Documentation is available on the official Unity website for other more particular methods.

<p><strong>Custom Key Mappings</strong></p>
<ol>
<li>Right click in the Assets window and select Create &gt; Input Actions</li>
<li>Give the asset a name like “Player Controls.”<img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.024.jpeg" alt=""></li>
<li>Double-click on Player Controls in the Assets window and add a new Action Map in the upper-left corner of the PlayerControls window by clicking the “+” icon beside Action Maps and giving it a name like “KeyMap” or “PlayerBindings” as shown.</li>
<li>Add an action by clicking the “+” icon beside Actions and give it a name like TapAction. An Action Map is a set of controls whereas Actions are the controls themselves.<img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.025.jpeg" alt=""> Note: An Action can have multiple key bindings.</li>
<li>Select the appropriate Action Type from the drop-down menu shown below.</li>
<li>Specify keybinds inside the KeyMap.</li>
</ol>
<p><strong>Using Mouse Clicks</strong></p>
<p>To delete objects within the game.</p>
<ol>
<li>Create an empty GameObject in your scene by right-clicking in the Hierarchy panel and selecting &quot;Create Empty&quot;.</li>
<li>Rename the empty GameObject to something descriptive, such as &quot;DeleteTarget&quot;.</li>
<li>Attach a Collider component to the &quot;DeleteTarget&quot; GameObject. This will allow it to detect mouse clicks on it. To do this, select the &quot;DeleteTarget&quot; GameObject in the Hierarchy panel and go to the Inspector panel. Under &quot;Add Component&quot;, search for &quot;Box Collider&quot; and add it to the object.</li>
<li>Create a new C# script and attach it to the &quot;DeleteTarget&quot; GameObject. To do this, right-click in the Assets panel, select &quot;Create&quot; &gt; &quot;C# Script&quot;, name it &quot;DeleteOnClick&quot;, and drag it onto the &quot;DeleteTarget&quot; GameObject in the Hierarchy panel.</li>
<li>Open the &quot;DeleteOnClick&quot; script in Visual Studio or your preferred code editor and paste the code I provided in the previous answer.</li>
<li>Save the script and return to Unity. The &quot;DeleteTarget&quot; GameObject should now be deletable when clicked with the mouse.</li>
<li>If you want to delete multiple objects, you can attach the script to each one or use a loop in the script to check for mouse clicks on all objects with a certain tag.</li>
</ol>
<p><strong>Speech Recognition<img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.026.jpeg" alt=""></strong></p>
<p>Create a dictionary for the KeywordRecognizer as shown.</p>
<p>Make sure to implement your actions. Below you can see I utilized the Continue and Play phrase commands to switch between scenes.</p>
<p>Collisions<img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.027.jpeg" alt=""><img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.028.jpeg" alt=""><img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.029.jpeg" alt=""></p>
<p><strong>Example of collision-event triggering:</strong></p>
<p>In the picture below you can see a target object (on the left) moving towards the trigger box in gray.</p>
<p>A few frames later the target turns green.<img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.030.jpeg" alt=""></p>
<p>When I step forward further until the target exits the triggering region, notice that the color is set back to black.</p>
<p>To achieve the color change functionality I added this script to the target prefab.</p>
<p><strong>Remember to always provide your scripts with all necessary assets whenever they refer to GameObjects or prefabs by dragging them from the assets folder into the corresponding field in the inspector window like so:<img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.031.jpeg" alt=""><img src="Aspose.Words.65edb1f7-055f-4c71-9702-4b6b5f8e72fe.032.jpeg" alt=""></strong></p>

#Asset Store 

Unity features a built-in asset store where you can download powerful tools and packages to implement features not supported by vanilla Unity. To access the Asset Store, click the “Window” tab to open a drop down menu. Select Asset Store to open up the Asset Store interface. Here you can search for different Assets, whether it be prefabs or utility interfaces. Some assets must be purchased but there are alternative free versions of most asset packages. Select the “Import” button to begin downloading the required files. Packages that contain functions and scripts usually come with installation wizards to simplify the installation process. Read the documentation for each asset package to ensure correct installation and functionality.

PDF DOWNLOAD OF THIS ARTICLE WITH FORMATTED SCREENSHOTS:
[Basic Game Development in Unity.pdf](https://github.com/ECE-180D-WS-2023/Knowledge-Base-Wiki/files/11066271/Basic.Game.Development.in.Unity.pdf)

[Basic Game Development in Unity.md](https://github.com/ECE-180D-WS-2023/Knowledge-Base-Wiki/files/11066221/Basic.Game.Development.in.Unity.md)

![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 024](https://user-images.githubusercontent.com/43686619/227627375-aa924a4e-f7b5-480b-9de8-6618cbf9241e.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 025](https://user-images.githubusercontent.com/43686619/227627378-859afce4-56e4-4872-b59a-1bda7a3a43bd.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 026](https://user-images.githubusercontent.com/43686619/227627380-495a2d02-1223-44b2-8dd2-c769a30f189a.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 027](https://user-images.githubusercontent.com/43686619/227627382-17b6f869-66bd-4671-9c36-287d9355073c.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 028](https://user-images.githubusercontent.com/43686619/227627385-bec83230-9892-4e1e-8efe-8e15e9fb068d.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 029](https://user-images.githubusercontent.com/43686619/227627387-f3e3c368-d986-4afb-883c-333ca1f25e6e.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 030](https://user-images.githubusercontent.com/43686619/227627392-637d7c74-32a2-486d-8842-433c2cf164e9.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 031](https://user-images.githubusercontent.com/43686619/227627393-bbce3590-1154-4edd-a09d-978094e32b1d.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 032](https://user-images.githubusercontent.com/43686619/227627397-4a392830-1e03-43c2-a117-14e713e4dbf9.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 001](https://user-images.githubusercontent.com/43686619/227627400-42892628-3965-4808-a0f5-00fadaaeade8.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 002](https://user-images.githubusercontent.com/43686619/227627401-ef394f4d-237f-4d0d-a890-5334147610a9.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 003](https://user-images.githubusercontent.com/43686619/227627403-2d52986d-1359-4aee-9770-10d6c8052155.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 004](https://user-images.githubusercontent.com/43686619/227627404-49357677-6322-405b-a9ee-7abd04c0e5e1.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 005](https://user-images.githubusercontent.com/43686619/227627409-de500da0-e8ae-4e98-866d-73c172954aa7.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 006](https://user-images.githubusercontent.com/43686619/227627411-b5b358d2-97b2-440c-84ef-0205d205b421.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 007](https://user-images.githubusercontent.com/43686619/227627414-87f96d28-9703-46f0-a754-4e3f00a59dfe.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 008](https://user-images.githubusercontent.com/43686619/227627416-18ac05f0-447d-4287-846a-ed5ce2c0f88e.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 009](https://user-images.githubusercontent.com/43686619/227627418-efbd37d0-f2bc-4c22-8da9-fbd6384acaee.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 010](https://user-images.githubusercontent.com/43686619/227627421-bbff4108-9dab-4b1c-8b9d-5ffcc1108b9f.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 011](https://user-images.githubusercontent.com/43686619/227627423-ffeef639-08af-4b04-b815-6212e4d27603.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 012](https://user-images.githubusercontent.com/43686619/227627427-8547acd0-579d-4489-8799-2a587e770d43.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 013](https://user-images.githubusercontent.com/43686619/227627429-fae535f4-5073-4acf-a864-02ede42323e0.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 014](https://user-images.githubusercontent.com/43686619/227627431-90ec26a1-e70b-42a1-9cd6-c24d31ea40e5.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 015](https://user-images.githubusercontent.com/43686619/227627434-e120fb1a-5ba6-4af0-9e65-c6f6e831cd84.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 016](https://user-images.githubusercontent.com/43686619/227627435-4a484df1-2514-4e35-9d6f-f0f500ae7104.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 017](https://user-images.githubusercontent.com/43686619/227627439-0eed2676-f6d1-4bbf-8bfd-b331e29e2b48.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 018](https://user-images.githubusercontent.com/43686619/227627440-49e88a0c-ab74-409c-9fd0-37368aa329c5.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 019](https://user-images.githubusercontent.com/43686619/227627442-99d97dcc-0868-4ebc-903f-3e79c30e92ab.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 020](https://user-images.githubusercontent.com/43686619/227627448-44dd7c5b-18d0-49b4-909d-f12034459529.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 021](https://user-images.githubusercontent.com/43686619/227627451-5a4d9053-2913-4669-b846-ae00132363e6.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 022](https://user-images.githubusercontent.com/43686619/227627453-43db9ce8-6f3f-40bf-b3cc-4740f82dc7ca.jpeg)
![Aspose Words 65edb1f7-055f-4c71-9702-4b6b5f8e72fe 023](https://user-images.githubusercontent.com/43686619/227627456-b77c8302-2bb7-46e7-9fcd-a5e67c431183.jpeg)
