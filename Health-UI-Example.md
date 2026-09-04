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
Start with an empty `GameObject`(GO) as a parent with a `Canvas` as a child
<img width="822" height="184" alt="image" src="https://github.com/user-attachments/assets/3a341b97-a609-49e5-b107-697b59a87802" />

