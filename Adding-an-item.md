Now, we will learn how to add an item. Items are essential to gameplay, as they are how the player carries things. Items work on a registration system, where unregistered items more-or-less do not exist.

Before we create our item, it is extremely important that we add some textures for it. Item textures should be in 'src/main/resources/assets/<your_mod_registry_name>/texture/item'.

![image](https://github.com/user-attachments/assets/6287f7bf-5083-45bc-ad75-e54b0ef4a8f4)

Once you have added your texture, inside of the `preInitialize` function inside of your mod's `Application` class, add the following:

    ItemRegistry.register(new Item()
    {
        @Override
        public @NotNull String getRegistryName()
        {
            return "item_bed_head_top"; //The registry name of your item. Cannot contain spaces or special characters. Must begin with 'item_'.
        }

        @Override
        public @NotNull String getDisplayName()
        {
            return "Bed Head"; //The display name of your item.
        }

        @Override
        public @NotNull String getTexture()
        {
            return "bed_head_top"; //The texture we previously added.
        }

        @Override
        public @NotNull Vector3f getColor()
        {
            return new Vector3f(1.0f); //The tint color of the item.
        }

        @Override
        public boolean isBlockItem()
        {
            return false; //Weather or not this item is linked to a block. We will get more into that later. If true, you must override getAssociatedBlock.
        }

        @Override
        public boolean isSmeltable()
        {
            return false; //Weather or not this item can be smelted. If true, you must override getSmeltingResult.
        }
    });

Now, you have added an item. You have no way of getting it in-game, so we will create a way.

The simplest way to get the item is to do `EntityPlayer.getLocalPlayer().getInventory().addItem(ItemRegistry.get("item_<name_of_your_item>").getId(), (byte) 10)`. You need to do it in the update method by creating global a boolean that only lets the statement above execute once before setting itself to false, not letting it execute anymore. This must be inside of another if statement testing if the level is 'overworld'.

    private boolean hasAddedItem = false;

    @Override
    public void update()
    {
        if (!hasAddedItem && LevelManager.getCurrentLevel().getName().equals("overworld"))
        {
            EntityPlayer.getLocalPlayer().getInventory().addItem(ItemRegistry.get("item_<name_of_your_item>").getId(), (byte) 10);
            
            hasAddedItem = true;
        }
    }

Congratulations! Now you have created and implemented a way to retrieve an item. 