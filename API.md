# InventoryFilled API

InventoryFilled allows developers to use useful methods and events by using the InventoryFilled API.  
**You can find the javadocs on https://daniel-vd.github.io/InventoryFilled/.**

### Usage
In the **InventoryFilledAPI** class you will find all methods you can use in your plugin.  
Example usage  
`InventoryFilledAPI.doesItemFit(Player player, Collection<ItemStack> drops)`.

All the other classes are custom events you can use in your plugin.  
Example usage   
<pre>@EventHandler
public void playerReceiveAlertEvent(PlayerReceiveAlertEvent e) {
    //Do something;  
}</pre>