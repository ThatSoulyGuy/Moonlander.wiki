Now that we have added an item, lets add a block!

In order to do this, we must add another directory to our `texture` folder. There should be one called `src/main/resources/assets/<your_mod_registry_name>/texture/item`, and the new one should be called `src/main/resources/assets/<your_mod_registry_name>/texture/block`.

![image](https://github.com/user-attachments/assets/1db296ce-b50c-4184-a3e3-bb2e890a5f0b)

Now that we have done that, lets go back into our item registration code from before. What we will want to do is return `true` in the function `isBlockItem`, to tell the game that this is a block item.

    @Override
    public boolean isBlockItem()
    {
        return true;
    }

Now, we will have to override the function `getAssociatedBlock` to return whatever block this item is a block item for.

    @Override
    public @NotNull Block getAssociatedBlock()
    {
        return BlockRegistry.get("block_<your_blocks_name>");
    }

Once we have done all of that, it is time to actually register the block!

    BlockRegistry.register(new Block()
    {
        @Override
        public @NotNull String getRegistryName()
        {
            return "block_bed_head_top"; //The registry name of your block. Cannot contain spaces or special characters. Must begin with 'block_'
        }
        @Override
        public @NotNull String getDisplayName()
        {
            return "Bed Head Top"; // The name of your block everyone sees
        }
        @Override
        public float getHardness()
        {
            return 5; //How hard the block is (0: Instabreak - 20: Painfully Slow)
        }
        @Override
        public float getResistance()
        {
            return 0; //How resistant this block is to explosions (0: Instabreak - 20: Hardest thing on the planet)
        }
        @Override
        public @NotNull String[] getTextures()
        {
            return new String[]
            {
                "bed_head_top", //The name of the texture you put in 'src/main/resources/assets/<your_mod_registry_name>/textures/block'. Is applied to the top face.
                "bed_head_top", //The name of the texture you put in 'src/main/resources/assets/<your_mod_registry_name>/textures/block'. Is applied to the bottom face.
                "bed_head_top", //The name of the texture you put in 'src/main/resources/assets/<your_mod_registry_name>/textures/block'. Is applied to the front face.
                "bed_head_top", //The name of the texture you put in 'src/main/resources/assets/<your_mod_registry_name>/textures/block'. Is applied to the back face.
                "bed_head_top", //The name of the texture you put in 'src/main/resources/assets/<your_mod_registry_name>/textures/block'. Is applied to the right face.
                "bed_head_top" //The name of the texture you put in 'src/main/resources/assets/<your_mod_registry_name>/textures/block'. Is applied to the left face.
            };
        }
        @Override
        public @NotNull Vector3f[] getColors()
        {
            return new Vector3f[]
            {
                new Vector3f(1), //A normalized RGB color for the top face
                new Vector3f(1), //A normalized RGB color for the bottom face
                new Vector3f(1), //A normalized RGB color for the front face
                new Vector3f(1), //A normalized RGB color for the back face
                new Vector3f(1), //A normalized RGB color for the right face
                new Vector3f(1) //A normalized RGB color for the left face
            };
        }
        @Override
        public boolean isInteractable()
        {
            return false; //Can you interact with this block via right-click?
        }
        @Override
        public boolean updates()
        {
            return false; //Does this block run something every tick?
        }
        @Override
        public boolean isSolid()
        {
            return true; //Is this block a liquid that you can walk through, or a solid that your can stand on?
        }
        @Override
        public @NotNull Item getAssociatedItem()
        {
            return ItemRegistry.get("item_bed_head_top"); //The registry name of the item associated with this block
        }
        public @NotNull List<AudioClip> getMiningAudioClips()
        {
            return List.of(AudioManager.get("block.mining.stone.0"), AudioManager.get("block.mining.stone.1"), AudioManager.get("block.mining.stone.2")); //The names of audio clips that can be used for mining, one is picked at random.
        }
        public @NotNull List<AudioClip> getBrokenAudioClips()
        {
            return List.of(AudioManager.get("block.break.stone.0"), AudioManager.get("block.break.stone.1"), AudioManager.get("block.break.stone.2"), AudioManager.get("block.break.stone.3")); //The names of audio clips that can be used once the block is broken, one is picked at random.
        }
    });

Congratulations! You have added a block. There is no need to put additional code here to give the player the block, as blocks are something that cannot be given as items. Instead, you must use the associated item to get a valid block representation in your inventory.