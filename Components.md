# Components

There are 3 kinds of components in the core of SharedValues
- `ScriptableObjectInstancer`
- `*Var*ValueListener`
- `*Var*ValueComparerListener`

The `ScriptableObjectInstancer` is the link for the instanced references

A `*Var*ValueListener` will listen whenever its reference has broadcasted and will invoke a UnityEvent(s) of the same type

A `*Var*ValueComparerListener` will listen to a value change, do a comparison and invoke a UnityEvent(s) if based on the comparison