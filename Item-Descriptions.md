# Explanation
Trashlib comes with a built-in description system that makes it really easy to add descriptions to items, with the potential for adding several lines.

Example:

![description_example](https://github.com/user-attachments/assets/eef5f477-3e33-4dba-8b83-01bc2fa5730c)

# Usage
Imagine we had the following language file:
```json
{
       "item.mymod.my_item": "My Item's Name"
}
```

To give `my_item` a description, all we need to do is add `.description.0` to the end of a copy of its translation key, like so:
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
