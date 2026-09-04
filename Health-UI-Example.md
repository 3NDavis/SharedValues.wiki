This health tutorial will show how to connect a health script to a UI element that displays the health as a number, and a UI element that displays the health as a meter.

To make a health UI start by making a 2 scripts:
-`Health.cs`
-`IntToStringConverter.cs`  _(This will added included when `SharedStrings` are added)_

Inside `Health.cs` add a `SharedIntReference` to track the integer value of the health

```CSharp
public class Health : MonoBehaviour
{
    [SerializeField] private SharedIntReference currentHealth;
}
```

We will need the integer value in the `IntToStringConverter.cs` and a string UI element.

```CSharp
public class IntToStringConverter : MonoBehaviour
{
    [SerializeField] private SharedIntReference value;
    [SerializeField] private TextMeshProUGUI healthText;
}
```

In `Health` we need a method to take damage so we will add a damage function. This damage function will modify the `currentHealth` SharedValueReference

```CSharp
public class Health : MonoBehaviour
{
    [SerializeField] private SharedIntReference currentHealth;
    [SerializeField] private SharedFloatReference currentHealthNormalized;
    
    public Damage(int damageAmmount)
    {    
         //This will broadcast the updated health value
         currentHealth.Value -= damageAmmount
    }
}
```

Back in the `IntToStringConverter` we need to listen to when the `currentHealth.Value` changes. We will start by subscribing to the reference in `OnEnable()` and unsubscribing in `OnDisable()` using `currentHealth.AddListener(Function)` and `currentHealth.RemoveListener(Function)` respectively.

The function we are adding as a listener needs to take in an int as a parameter so it can hear the new value. We can then use that new value to set the UI text.

```CSharp
public class IntToStringConverter : MonoBehaviour
{
    [SerializeField] private SharedIntReference value;
    [SerializeField] private TextMeshProUGUI healthText;

    OnEnable()
    {
        value.AddListener(UpdateText);
    }

    OnDisable()
    {
        value.RemoveListener(UpdateText);
    }

    private void UpdateText(int newValue)
    {
        healthText.text = newValue.ToString();
    }
}
```

That's it for the coding for the Health Number UI. To add just a little more were going to add a meter to also track the health.

More than one thing may want to listen to the `normalizedHealth`, so we will do the math inside of `Health` and broadcast the result. 

To be able to normalize a value we need a maximum and a minimum. The minimum is 0 (dead) but we don't have a maximum yet so we will add that as well.

```CSharp
public class Health : Monobehaviour
{
    [SerializeField] private SharedIntReference maxHealth;
    [SerializeField] private SharedIntReference currentHealth;
    [SerializeField] private SharedFloatReference currentHealthNormalized;

    void Start()
    {
         //probably a good idea to set the currentHealth to the maxHealth in case the currentHealth is at a weird value
         currentHealth.Value = maxHealth.Value;
    }

    public Damage(int damageAmmount)
    {    
         //This will broadcast the updated health value
         currentHealth.Value -= damageAmmount;
         
         //Normalization Math
         float normalizedValue = ((float)currentHealth.Value) / ((float)maxHealth.Value);
         
         //Set the SharedValueReference to broadcast the change
         currentHealthNormalized.Value = normalizedValue;
    }
}
```

That's all the code, the rest is Unity Components
Start with an empty `GameObject` as a parent with a `Canvas` as a child
<img width="822" height="184" alt="image" src="https://github.com/user-attachments/assets/3a341b97-a609-49e5-b107-697b59a87802" />

On your root GO add a `ScriptableObjectInstancer` and the `Health` components. We don't need the maxHealth to be shared (right now perhaps?) so we will leave it as a value of 100. The  Let's assume that we will use more than one of this GO so we will make `currentHealth`, and `currentHealthNormalized` instanced
<img width="445" height="498" alt="image" src="https://github.com/user-attachments/assets/f3bf3d1a-face-4917-88ad-af4219f5dd78" />

In order to instance a `SharedValue` we need a global `SharedValue` In your project window, Right click go to: `Create/SharedValues/Values/Primatives/Int`
and `Create/SharedValues/Values/Primatives/Float` for the `currentHealth` and `currentHealthNormalized` Values, give them a name.

<img width="314" height="47" alt="image" src="https://github.com/user-attachments/assets/fa44ba69-e229-4ab7-ae30-d7ab20e7b749" />

Back in the `Health` component, Set the `Instancer` to the `ScriptableObjectInstancer` on the same GO, and each variable to its corresponding `SharedValue`

<img width="453" height="308" alt="image" src="https://github.com/user-attachments/assets/1023dfdb-d962-46e4-9a4b-1ba4cdbef7bd" />

With our `Health` component fully setup we will move to the UI.

As a child of the Canvas add an Image and a TextMeshPro-Text objects. Set them up however you like.

The `Image Type` needs to be set to `filled`. (the option doesn't appear until a sprite is set)

<img width="457" height="295" alt="image" src="https://github.com/user-attachments/assets/3305b22a-eb7d-47b8-9821-504346435c44" />

Add the IntToStringConverter to the HP Number UI GameObject, Set it up using the root GO as the instancer. This way the health component and the UI have the same instancer.

<img width="803" height="232" alt="image" src="https://github.com/user-attachments/assets/33262c2a-4e08-4e4e-8080-8d7ecdabf8f1" />

For the fill image we are going to use the `FloatValueListener` to listen to the change in a value and broadcast a `UnityEvent`

Add a `FloatValueListener` to the `Image` GameObject.

Setup the listener to use the Instanced version of `currentHealthNormalized`
> Same as the text UI make sure the instancer is the one on the root GO.
This will broadcast the `UnityEvent` whenever the value is updated (so whenever damage is dealt)

To set the fillImage's fill set the target in the `UnityEvent` to the `image` and set the method to the static parameter `float fillAmmount`

<img width="798" height="325" alt="image" src="https://github.com/user-attachments/assets/d6f60de0-4268-4191-9550-6fda2d5c9ff1" />

That's it!

Whats nice about this is none of the 3 components need to know that the others exist so you can mix and match using different combinations and values.