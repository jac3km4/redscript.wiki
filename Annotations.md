## Annotations
The compiler supports a number of annotations. Their main purpose is to make it possible to modify existing in-game functions and classes.
You can find all of the available annotations below.

- #### Replace method
This annotation needs to be followed by a method definition where the function signature matches some existing method in the specified class (CraftingSystem in the example below). The matching method will be replaced with yours.
```swift
@replaceMethod(CraftingSystem)
private final func ProcessCraftSkill(xpAmount: Int32, craftedItem: StatsObjectID) {
...
```

- #### Add method
This annotation needs to be followed by a method definition that will be added to the target class. The new method will be visible to other code using this class.
```swift
@addMethod(BackpackMainGameController)
private final func DisassembleAllJunkItems() {
...
```

- #### Replace global
This annotation needs to be followed by a function definition where the function signature matches some existing global function in the game. The matching function will be replaced with yours.
```swift
@replaceGlobal()
public static func CreateExpEvent(amount: Int32, type: gamedataProficiencyType) -> ref<ExperiencePointsEvent>
...
```
_note: this is known not to work for some native functions_

- #### Add field
This annotation needs to be followed by a field definition that will be added to the target class. The new field will be visible to other code using this class.
```swift
@addField(PlayerPuppet)
let dummy: Int32;
```
