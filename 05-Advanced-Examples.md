# Example 1 - Showing player data in the RichPresence

First, you will need to set up a player script. For this example, I will use a blank script with a few variables to show how easy it is to display data in the RichPresence.

The player code I will be using for this example:

```csharp
using UnityEngine;

public class PlayerManager: MonoBehaviour
{
    public int Health;
    public int MaxHealth;
    public int Kills;

    // Start is called before the first frame update
    void Start()
    {
        // Your start function code...
    }

    // Update is called once per frame
    void Update()
    {
        // Your update function code...
    }
}
```

First, we create a reference to the RichPresence in the script, in this example, I'll put it under the variables:

```csharp
   public int Health;
   public int MaxHealth;
   public int Kills;

   public DiscordRichPresence richPresence;
```

Next, in the `Start()` function we need to add the following line:

```csharp
   void Start()
   {
       richPresence = GameObject.FindGameObjectWithTag("RichPresence");
       // Rest of the code...
   }
```
The line we just added is going to auto-assign the RichPresence to the player script. The game object with the RichPresence script has the tag attached by default, however, you may have to add it by hand if you didn't create it through the scene hierarchy context menu.

Next, we have to decide which field we want to display the data in, usually, data is displayed in the "State" field of the RichPresence but you may use the "Details" field also. In this example, I will put it in the "State" field.
We will do that with the following line

A: Using static RichPresence
```csharp
   void Update()
   {
       richPresence.State = "Kills: " + Kills.ToString();
   }
```

B: Using Scene-Based RichPresence (For this you will need to add a `using UnityEngine.SceneManagement;` to the top.
```csharp
   void Update()
   {
      richPresence.presenceItems[SceneManager.GetActiveScene().buildIndex].State = "Health: " + Health.ToString() + "/" + MaxHealth.ToString();
   }
```

That's it for this example.


## Example 2 - Adding game invites (SOON)