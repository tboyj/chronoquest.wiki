# **👋 Welcome**
Welcome to the documentation
# 📝 InventoryScript

## 🧩 Feature Summary

- Uses `List<Item>` for inventory storage  
- Prefill inventory with empty `Item` placeholders in `Awake()`  
- Robust add logic  
- `AddItem(Item)` now checks for an existing stackable item, merges quantities up to `maxStackSize`, and falls back to `AssignSlot()`  
- Automatically calls `RefreshAllGUISlots()` after any addition  
- Dedicated slot assignment  
- Extracted free-slot search into `AssignSlot(Item)` for clarity and reuse  
- `RemoveItem(int index)` decrements stackable items or clears the slot and re-adds an empty `Item`  
- Triggers `RefreshAllGUISlots()` to update the UI  
- Selection tracking  
- Added `SetSelectedIndex(int)` and `GetSelectedIndex()` for hotbar or UI focus management  
- Pickup system overhaul  
- Tracks `objectInTrigger` and `currentStorable` in triggers  
- Handles item pickup on key press in `Update()` rather than on `OnTriggerEnter()`  
- UI synchronization  
- Introduced `RefreshAllGUISlots()` to loop through all `ItemGUI` components and call `RefreshFromInventory()`

## 🔍 Function Summary

### 1. `AddItem(Item addingItem)`  
- Search for an existing stackable item using `inventory.Find(...)`  
- If found and capacity remains, increase `existingItem.quantity`  
- If stack full or non-stackable, call `AssignSlot(addingItem)`  
- Invoke `RefreshAllGUISlots()` to notify the UI  

### 2. `AssignSlot(Item addingItem)`  
- Iterate from index `0` until an empty slot (`item == null`) is found  
- Place `addingItem` into the first free slot  
- Log the final index for debugging with `Debug.Log(...)`  

### 3. `RemoveItem(int index)`  
- Fetch the target `Item` via `GetItemFromIndex(index)`  
- If `quantity > 1`, decrement; otherwise remove and append an empty `Item`  
- Call `RefreshAllGUISlots()` for UI update  

### 4. Pickup Handling  
- `OnTriggerEnter(Collider)` sets `currentStorable` and `objectInTrigger`  
- `OnTriggerExit(Collider)` clears trigger flags  
- In `Update()`, on `KeyCode.E` when `objectInTrigger`, calls `AddItem(currentStorable.ReturnItemForInventory())`  

### 5. `RefreshAllGUISlots()`  
- Uses `FindObjectsOfType<ItemGUI>()` to retrieve every slot UI  
- Calls `RefreshFromInventory()` on each to sync visuals to data  


## 🧠 Design Notes

- Multipanel UI  
  We envisioned a page-based inventory that let players flip through their inventory using a page system so that it could form within a single grid. Under the hood, this would involve indexing panels and calling a method like `ShowPanel(int index)` to activate one `RectTransform` while hiding others. 
However, during development, the tabbed interface was removed in favor of a single paged inventory layout to streamline implementation and reduce UI complexity. This decision allowed for faster iteration and a more focused design pass, while still retaining the underlying structure—such as the `panels` list and `inventoriesRoot`—to support future expansion. If tab toggles or multi-page switching are reintroduced later, they can be layered on without needing to rewrite the core inventory logic.

- Hotbar Null Deselection  
  We debated clearing the active selection when a player clicked an empty hotbar slot (`slotIndex` set to `-1`) so that no item remained “in hand.” Implementing this would require detecting a `null` target in `OnDrop(PointerEventData)` in order to switch to null. Due to recurring issues with ghost items—such as lingering visuals, misaligned drag targets, and inconsistent raycast behavior—we opted to keep hotbar selection persistent. This approach reduced the number of edge cases around null selection and drag cleanup, especially when interacting with empty slots or rapidly switching items. By maintaining a stable selection state, we avoided the need for additional deselect logic and ensured smoother drag-and-drop flow across both hotbar and inventory slots.

- Centralized Inventory Logic  
  By consolidating all add, remove, and lookup operations in `InventoryScript`, we ensured that the inventory data remains the single source of truth. This centralization means that regardless of how many UI panels or hotbars you introduce, they all call into the same methods—`AddItem()`, `RemoveItem()`, and `GetItemFromIndex()`. It prevents divergent behavior across UI variations and makes future features—like panel-specific filters or deselect logic—simply additional layers on top of the existing data pipeline.

- Extracted Assignment and Refresh  
  We pulled slot-finding logic out into `AssignSlot(Item)` and UI-sync logic into `RefreshAllGUISlots()`. This separation means you can later hook panel-switch events or hotbar deselect calls around these methods without touching the core add/remove code. For example, integrating panel change would involve calling `RefreshAllGUISlots()` only on the currently visible panel’s `ItemGUI` components, rather than rewriting how items are assigned.

- Iteration-First Architecture  
  The current design prioritizes rapid iteration and minimizes UI complexity for the first pass. By keeping the inventory as a single grid and the hotbar selection always active, we focused on nailing down stack logic, trigger-based pickups, and UI syncing. At each stage, we kept extension points—like the `panels` list and the `indexOfSelected` setter—ready for future enhancements. This approach lets us ship a stable core now and layer on multipanel support or null-slot deselection in subsequent updates without a major refactor.
