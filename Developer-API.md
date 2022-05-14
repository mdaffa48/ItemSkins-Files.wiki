To access the API, use `ItemSkins.getAPI()` to get the instance of `ItemSkinsAPI`

```java
public class ItemSkinsAPI {

    /**
     * Apply items' skin with the new one, it will override the current skin
     *
     * @param stack - the {@link org.bukkit.inventory.ItemStack} object
     * @param skin - the {@link com.muhammaddaffa.itemskins.skins.Skin} object
     * @return - return true if the skin is changed
     */
    public boolean applySkin(@NotNull ItemStack stack, @NotNull Skin skin);

    /**
     * Create a physical skin
     *
     * @param skin - the {@link com.muhammaddaffa.itemskins.skins.Skin} object
     * @return - the {@link org.bukkit.inventory.ItemStack} of the physical skin
     */
    public ItemStack createPhysicalSkin(Skin skin);

    /**
     * Get the {@link org.bukkit.inventory.ItemStack} object for the skin remover
     *
     * @return - the {@link org.bukkit.inventory.ItemStack} of the skin remover
     */
    public ItemStack createSkinRemover();

    /**
     * Clear or remove any skin bound to the item
     *
     * @param stack - the {@link org.bukkit.inventory.ItemStack} object
     * @return - return true if the skin is cleared
     */
    public boolean clearSkin(@NotNull ItemStack stack);

    /**
     * Get {@link com.muhammaddaffa.itemskins.skins.Skin} object from {@link org.bukkit.inventory.ItemStack}
     *
     * @param stack - the item stack object
     * @return - the {@link com.muhammaddaffa.itemskins.skins.Skin} object
     */
    @Nullable
    public Skin getSkinFromItem(@NotNull ItemStack stack);

    /**
     * Get {@link com.muhammaddaffa.itemskins.skins.Skin} object from a physical skin
     *
     * @param stack - the item that will be checked
     * @return - the {@link org.bukkit.inventory.ItemStack} object
     */
    @Nullable
    public Skin getSkinFromPhysicalSkin(ItemStack stack);

    /**
     * Get specific skin by material and the skin name
     *
     * @param material - the material type of the skin
     * @param name - the name of the skin
     * @return {@link com.muhammaddaffa.itemskins.skins.Skin} object
     */
    @Nullable
    public Skin getSkin(Material material, @NotNull String name);

    /**
     * Get the list of skins on specific material
     *
     * @param material - the material type of the skin
     * @return - list of skins
     */
    public List<Skin> getSkins(Material material);

    /**
     * Check if {@link org.bukkit.inventory.ItemStack} has a ItemSkins' skin
     *
     * @param stack - the {@link org.bukkit.inventory.ItemStack} object
     * @return - true if the {@link org.bukkit.inventory.ItemStack} has a skin
     */
    public boolean hasSkin(@NotNull ItemStack stack);

    /**
     * Check if the item is a physical skin
     *
     * @param stack - the {@link org.bukkit.inventory.ItemStack} object
     * @return - return true if the item is a physical skin
     */
    public boolean isPhysicalSkin(@NotNull ItemStack stack);

    /**
     * Check if the item is a skin remover
     *
     * @param stack - the {@link org.bukkit.inventory.ItemStack} object
     * @return - return true if the item is a skin remover
     */
    public boolean isSkinRemover(@NotNull ItemStack stack);

}
```