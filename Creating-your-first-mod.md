Welcome to beginning of your Moonlander modding journey! Lets begin.

What you will first need to do is create a new project in your preferred programming IDE. I will be using IntelliJ IDEA through out this tutorial.

First create a new Java **23** project

![image](https://github.com/user-attachments/assets/a454806e-3906-4c54-a734-2694c70fe2e8)

Then, what you will need to do is create a new folder inside of your project's directory, and call it 'library'.

![image](https://github.com/user-attachments/assets/b27f1b57-8d16-4e87-b96b-2bc30acc0ca5)

Now, inside of the library folder, put the jarfile included in the latest release of the game

![image](https://github.com/user-attachments/assets/073d551c-1a4c-4cbe-92cd-8a912bf7bf66)

Then, add the file as a library

![image](https://github.com/user-attachments/assets/bafa92a2-6f5c-4dcd-8089-47ac4c4ee4bb)

![image](https://github.com/user-attachments/assets/020985e1-0f49-4c8a-b130-8559f2783186)

Then, create an artifact for the mod

![image](https://github.com/user-attachments/assets/4fa7a623-daee-4eb4-b790-f662cc843751)

And set it to be included in the project build

![image](https://github.com/user-attachments/assets/5625a06c-4244-4ca6-bc40-16a9d670bcf7)

The last thing we need to do is to configure our sources to be src/main/java, and our resources to be src/main/resources. You may need to add files.

![image](https://github.com/user-attachments/assets/53fc8771-ee3e-46eb-9a7f-50c09d07964d)


Now we have completed the setup portion, and we can start writing some code!

Create a new Java file inside of src/main/java/com.yourdomain.yourmodname, and call it 'Application'. **It needs to be called application, or the mod will not load.**

![image](https://github.com/user-attachments/assets/88f36675-3eaf-4a21-947b-e9ab02d2dc7e)

Inside of there, create a class called Application (**It needs to be called Application or the mod will not load**), and have it implement `Mod`

    public class Application implements Mod
    {
        @Override
        public @NotNull String getRegistryName()
        {
            return "my_mod";
        }

        @Override
        public @NotNull String getDisplayName()
        {
        return "My Mod";
        }

        @Override
        public @NotNull Collection<String> getAuthors()
        {
            return List.of("ThatSoulyGuy");
        }

        @Override
        public @NotNull String getDescription()
        {
            return """
                   Just a test mod
                   """;
        }

        @Override
        public void registerPatches()
        {
            //Nothing here for now...
        }

        @Override
        public void preInitialize()
        {
            System.out.println("Hello from preinit");
        }

        @Override
        public void initialize()
        {
            System.out.println("Hello from init");
        }

        @Override
        public void update()
        {

        }

        @Override
        public void render()
        {

        }
    
        @Override
        public void uninitialize()
        {
            System.out.println("Hello from uninit");
        }
    }


Now go into Build -> Build Project

![image](https://github.com/user-attachments/assets/b8b520b6-cd3b-4d89-99ac-ada47152e531)

And build the project. Take the resulting artifact (jar), and plop it down into the game's mods folder (C:\Users\<your_username>\AppData\Roaming\Moonlander\mods). If it does not exist, create it.

Congratulations! Your have made your first mod. You may see debug statements in the console like 'Hello from preinit', 'Hello from init', etc.