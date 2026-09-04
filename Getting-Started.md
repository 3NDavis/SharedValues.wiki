## The Triad
The 3 main tools that are used in SharedValues are:
- `SharedValue` (ScriptableObject)
- `SharedValueReference` (Serializable Class)
- `ScriptableObjectInstancer` (Component)


The `SharedValueReference` provides flexibility in what type of value you can use. It it the recommended option to use in `Monobehaviours`.
It is possible to use in `ScriptableObjects` but instancing can get complicated. (More Info Coming Soon)

The `SharedValue` is a project wide scene independent variable stored in a `ScriptableObject`

The `ScriptableObjectInstancer` limits the range of the `SharedValue` to within the scope of the same `ScriptableObjectInstancer`

## The Difference Between `SharedValue` and `SharedValueReference`
`SharedValue` is a `ScriptableObject`, making them scene independent, and globally accessible.

`SharedValueReference` is a container that lets the user decide between a `variable`, a `SharedValue` and an `InstancedValue` using a `SharedValue` and a `ScriptableObjectInstancer`

A `SharedValueReference` can do everything a `SharedValue` can do (With 1 exception), so they are the recommended reference type to use.
 - A `SharedValueReference` is difficult to use inside of `ScriptableObjects` if you are using the `InstancedValue`

## Using The Triad
### Referencing
To reference a `SharedValue` or a `SharedValueReference` add them a private serialized field to your class
- `[SerializeField] private SharedValueReference<T>`
- `[SerializeField] private SharedValue<T>`

You can either use the generic after `SharedValueReference<T>` although its recommended to use the shorthand class names to prevent accidentally referencing a `SharedValue` that can't be used.
The provided set of SharedValues are 
`bool`, `int`, `float`, `Vector2`, `Vector3`, `Color`, `Quaternion`, and `Curve` (`strings` to come)
with the shorthand class names being `Shared*Var*Reference`

Because of the way unity works you may not be able to set `SharedValue<GenericType>` because `ScriptableObjects` can't be created from a generic class.
(More on Creating custom shared values Coming Soon)

```CSharp
public class Health : Monobehaviour
{
    //These two lines produce the same result
    [SerializeField] SharedValueReference<float> reference;
    [SerializeField] SharedFloatReference reference;
}
```

### Setting The Value
There are 3 ways to set a value in `SharedValues` (Works regardless of what kind of reference you are using)
- `reference.Value = newValue`
- `reference.SetValueWithoutNotify(newValue)`
- `reference.SetValueWithBroadcastIfChange(newValue)`

`reference.Value` will set the value and broadcast a message to any listeners that have the same reference

`reference.SetValueWithoutNotify(newValue)` will set the value

`reference.SetValueWithBroadcastIfChange(newValue)`will set the value and broadcast if the `currentValue` != `newValue` 

### Reading The Value
There are 2 ways of "reading" a value
- Subscription
- `reference.Value`

Subscription is the recommended method since methods that are listening will only be called when a value change is broadcast
`reference.Value` can be useful in `Update()` and will read changes in the value even if its set and it doesn't broadcast
```CSharp
OnEnable()
{
    reference.AddListener(Foo);
}
Foo(var variable)
{
    //only is called when reference broadcasts
}

Update()
{
    //called every frame and will receive changes regardless of broadcasts
    var val = reference.Value
}
```

<img width="434" height="165" alt="image" src="https://github.com/user-attachments/assets/92db86aa-4c39-482e-8402-ae780fd826c9" />

<img width="457" height="154" alt="image" src="https://github.com/user-attachments/assets/8e389f53-1499-464c-8fbb-152fe9608f65" />
