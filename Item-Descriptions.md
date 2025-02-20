# Explanation
Trashlib comes with a built-in description system that makes it really easy to add multilined descriptions to items.

# Usage
To give an item a description, go to your mod's language file... Let's use this as an example:
```json
{
       "item.mymod.my_item": "My Item's Name"
}
```

To give this item a description, all we need to do is add `.description.0` to the end of a copy of that translation key, like so:
```json
{
       "item.mymod.my_item": "My Item's Name"
       "item.mymod.my_item.description.0": "My Item's Description"
}
```

If we do that again, but replace the `0` with a `1`, then another line will be added to the description. This can be repeated infinitely.
```json
{
       "item.mymod.my_item": "My Item's Name"
       "item.mymod.my_item.description.0": "My Item's Description"
       "item.mymod.my_item.description.1": "My Item's Description's Second Line"
}
```
