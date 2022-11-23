# Welcome to the WIKI!

## Setup
1. Find your Plugin Folder. <br>
![Plugin Folder](https://user-images.githubusercontent.com/112089017/203547472-54301c22-7817-4079-bfa5-a50a2f2f616f.jpg)
2. Go into this Folder.<br>
![Plugin_Folder_empty](https://user-images.githubusercontent.com/112089017/203547774-4e644357-5a56-4288-8edc-28124a36bd20.jpg)
3. Paste the Plugin.jar that you got from the Releases in here.<br>
![Plugin_inside_folder](https://user-images.githubusercontent.com/112089017/203548125-becd064a-1479-492d-96f4-ce078abb9f4c.jpg)
4. Now start the Server so everything that is needed generates. After it's fully started, You can stop it again.
> Your Plugin Folder should now resemble something like this<br>
![Plugin_Generated](https://user-images.githubusercontent.com/112089017/203548571-c9b2109b-2657-472a-a05e-a73898fb0abf.jpg)

To change the Config, go to the Point Config editing

## Config editing
1. Go inside the Folder of the Plugin, i.e., → Upgradable_Items, in here you should find a config.yml<br>
![Config](https://user-images.githubusercontent.com/112089017/203549166-9b4e1daa-9c1e-4a37-a074-d4740f9f0d21.jpg)
2. Open it with the Editing Tool of your choice. I.e. VIM, Notepad/Notepad++, VS Code ← Why ???
> Here you find something akkin to this Image<br>
![Config-Contents](https://user-images.githubusercontent.com/112089017/203549594-de29c7ee-6200-4ce5-817b-515036e5cd10.jpg)
3. To now edit it, you need to add new Lines.
> **1.** For the first_ingredient You need to add 2 New Lines which <br>
> 1. is the Item that is supposed to be Upgraded
> 2. is the Item it supposed to Upgrade to
> **2.** The second_ingredient is also needed, as you cannot Upgrade something without losing something else <br>
Examples: <br>
![Example_1_Config](https://user-images.githubusercontent.com/112089017/203551407-3fbba8af-37c6-4b66-86a9-8b0c05b6210f.jpg)
![Example_2_Config](https://user-images.githubusercontent.com/112089017/203551660-234bd176-73ac-41c4-939a-b3bf1c5b6e6d.jpg)

**IMPORTANT NOTES**
- All the Items need to be written like the [Material Enum](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html). 
- Every second_Ingredient needs a VOID_AIR between each other 


