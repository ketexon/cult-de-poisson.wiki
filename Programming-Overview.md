# Conventions
Use C# naming conventions. Briefly: camelCase for local vars and non-public member vars, PascalCase for types, public member vars, properties. Make sure code is formatted using default VS formatter (on windows, Ctrl+K Ctrl+D). You can also name private variables with an underscore, notably for properties.

Name ScriptableObjects with "NameSO".

# Architecture

## Items

Items are anything the player can hold, and currently includes:
- Fishing Rod
- Fish Item

Items are described by an `ItemSO` asset, which contains the item's name and its prefab (at this point). The prefab must have a script deriving `Item` on it.

> Implementation note: `ItemSO`s are referentially unique (as compared to Prefabs, which are usually duplicated at runtime), so you can do comparisons with them (eg. `if (playerItem.EnabledItem == fishingRod)`, which would not work if we were comparing a prefab to the instantiated GameObject).

Items are managed by the `PlayerItem` script (on the Player). This is what manages what items are owned by the player, switching between items, and activating items. When an item is enabled, the current item's GameObject is destroyed and the new item's prefab is instantiated. 

The player holds some items in their "inventory" (represented by an `ItemSO` list). You can cycle the items using the scroll wheel.

All items that aren't in the item wheel are called temporary items, and can be enabled programmatically (eg. the Fishing Rod enables the Fish Item as a temporary item when you collect a fish).

Since the `PlayerItem` script instantiates a new item immediately but destroys the old item next frame (that's how `Destroy` works), the old item can interact with the new item even after the items get swapped. For example, the Fishing Rod enables the Fish Item and then calls the Fish Item's `SetFish` function to set which fish is being held, which would not be possible if the Fishing Rod got destroyed immediately.

There are some utility functions for Items, seen in the `Item` base class. Notably, a callback for when the item is used (`OnUse`, spacebar), a callback for immediately after the item is Destroyed (`OnStopUsingItem`), and an initialization function (`Initialize`) that stores protected member values for the player `GameObject` (`player`), the `PlayerInput` (`playerInput`), and the `PlayerItem` (`playerItem`).

### Input

`PlayerInput` sends events that you can configure in the editor. Since items are created at runtime, you cannot hook up input events to them in the editor. Thus, they have to be done by hand using `InputAction`s (see [Input System's docs for Responding to Actions](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.8/manual/RespondingToActions.html#responding-to-actions-using-callbacks))

The input system has an `InputActionReference` class which allows you to reference a specific input action (eg. `UseItem`, `Move`) in the editor, which you can then access the `InputAction` via `InputActionReference.action`. You can then register callbacks to the `InputAction` by creating a function with the signature `void (InputAction.CallbackContext ctx)` (eg. `void OnMove(InputAction.CallbackContext ctx)`) and subscribing to the `InputAction.started`, `InputAction.performed`, and/or `InputAction.canceled` callbacks by doing `inputActionAsset.asset.performed += MyFunction`. Usually, you subscribe to `performed` for buttons and `performed` and `canceled` for values. **Importantly**, once your object gets destroyed (in `OnDestroy`), you must *unregister* from these events, or else there will be null reference exception, by doing `inputActionAsset.asset.performed -= MyFunction`.

Check the `FishingRod` `Initialize` and `OnDestroy` for an example of subscribing and unsubscribing to input actions.

## Fish
There are a lot of types of fish instances, for example, the fish in the water, the fish in your hand, the fish in the notebook. These are all gathered into one FishSO asset. 

The FishSO asset currently holds:
- The Fish's name
- The Fish's in-water prefab
- The Fish's in-hand prefab

> Implementation note: you cannot swap animation controllers at runtime. If there are two animators for a fish, the only way to swap between them is to have two separate prefabs. The alternative is to use separate state loops for the in-water and in-hand.

## State

We want to have global state mainly managed by ScriptableObject assets, since they can be referenced in the editor.

Global parameters are in the `GlobalParametersSO` class.

## Utility Functions

See Assets/Objects/Util for utility functions.

### SingletonBehaviour

You can derive `SingletonBehaviour<MyClass>` instead of `MonoBehaviour` if you want a singleton, accessible statically through `SingleTonBehaviour<T>.Instance`

### Extensions

C# extensions allow you to write "custom member functions" (Visual Studio has a slightly different icon for them, but they are used all the time in Unity APIs). These are useful for general-purpose extensions to existing classes and is better than using static functions (syntactically, `Util.ProjectXZ(vector)` is uglier than `vector.ProjectXZ()`).

Right now, we have extensions for checking whether a `LayerMask` contains a layer (`LayerMask.Contains(int layer)`), and an extension for projecting a vector to the XZ plane (`Vector3.ProjectXZ()`). Please add any general-purpose extensions to this file.

### FindUtil

This is a really cool set of functions that lets you find Objects in the Editor. The main reason you want to find Objects in the editor is so that when you add a component/create a ScriptableObject, its values default to something custom using the `void Reset()` function. Basically, any time you have a serialized field for a component and you know (or could guess) where that component is, use `Reset` to try to find it automatically. For example, if you have a custom text box with a `TMP_Text tmp` component that is in one of the children, you can do

```c#
void Reset() {
    tmp = GetComponentInChildren<TMP_Text>();
}
```

to automatically try to find that `tmp` so you don't have to assign it manually in the editor. This gets very useful when you have a lot of serialized fields (see FishingRod). 

However, for more complex things like if there are two `TMP_Text` components in the children and you want to select the one whose GameObject includes the word "label" (case-insensitive), this gets a bit trickier. 

`FindUtil.Query<Component>(MonoBehaviour thisComponent)` makes this easier, which is mainly a simple API to `GetComponent*` functions. (Note, I think you can also use the search API to do this but whatever). So, to do what I said above, it would be:

```c#
void Reset(){
   tmp = FindUtil.Query<TMP_Text>(this)
      .InChildren
      .NameContains("label", insensitive: true)
      .Execute();
}
```

However, it also has other utilities. To find a singleton asset (like `GlobalParametersSO`), you can do:

```c#
void Reset(){
    parameters = FindUtil.Asset<GlobalParametersSO>();
}
```

And to do a more complex search for an asset (eg. FishSO finding Prefabs in the same directory with a specific name):

```c#
void Reset()
{
    InHandPrefab = FindUtil.QueryAsset<GameObject>()
        .SiblingTo(this)
        .NameContains("hand", insensitive: true)
        .Execute();
}
```