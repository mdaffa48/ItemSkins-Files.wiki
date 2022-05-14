On this page, you will learn some useful tutorials that might be used when using the ItemSkins plugin.

# How to add a skin
> To add a texture to your resource pack please refer to this tutorial (coming soon)<br>
1. Go to the `skins` folder and create a `yml` file (example: `custom_sword.yml`)
   - (Optional) Create another folder inside the `skins` folder so you can easily organize the files. ItemSkins will load anything inside the `skins` folder.
2. Make sure the file's name is unique because we're going to use that to identify the skin.
3. Copy the contents of an [existing skin file](https://github.com/mdaffa48/ItemSkins-Files/blob/main/skins/darksaber.yml) to your new file
4. Modify the contents so they will match and fit your needs.
> Preview Skin is a client-based armor stand that has arms and is being teleported every tick
   - Change the material of the skin
   - Change the custom model data to the custom model data that you have configured on the resource pack.
   - (Optional) Change the permission to use the skin.
   - Change the details of the preview skin, this information will be used when the player previews the skin.
     - Available preview type: `HEAD`, `RIGHT_ARM`, `LEFT_ARM`
     - (Optional) Change the preview duration (time is in seconds).
     - Modify the armor stand's Euler angle so the preview will look good [(Check this site for defining the angle)](https://haselkern.com/Minecraft-ArmorStand/)
     - Change the `available`, `unavailable`, and `physical skin` item details.
5. Save the files and reload the plugin using `/itemskins reload` or restart the server
6. If there are no errors in the console, you're good to go and the skin can be accessed on the gui.

# Adding resource packs to your server