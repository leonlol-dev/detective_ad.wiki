Welcome to the detective_ad wiki!

I'm placing this here so I don't forget how to do certain tasks such as Evidence and teach you guys how to make items. 
It's a little bit tedious but I will refine it when I find the time.

## How to make a Evidence Inventory Item

1. Go to "Scripts/Evidence/Items" folder and right click it, then create -> Evidence Item.
2. Set the variable e.g. name, id and icon.  (TIP: Highly recommend you lock your evidence item on the top right should have a lock symbol.)
3. Make a new GameObject and set the tag as "InventoryEvidence"
4. Add Item Controller Script.
5. Add the Evidence Item you made with the name, id and icon to the Item Controller.
6. Turn that GameObject into a prefab.
7. Add that prefab to the Evidence Item Object.

## Ink Dialogue System

The dialogue system within our game uses Ink, A video game dialogue programming language tool. 

Watch this tutorial to get the gist: https://www.youtube.com/watch?v=KSRpcftVyKg

How to implement Ink files into our project:
1. Go to Dialogue folder, right click add a ink file.
2. Make a new GameObject (usually NPC or Specific item that may trigger a dialogue event) add a Trigger Sphere Collider.
3. Add Dialogue Trigger and add the JSON of the ink file.
