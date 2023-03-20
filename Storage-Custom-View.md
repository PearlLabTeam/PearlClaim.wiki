**Our storage system offers the flexibility to display claims in multiple custom views, unlike a rigid static view that is commonly used in other systems. With our system, you can create different GUI with unique views and buttons that cater to specific needs. You can create a different storage GUI for each preset with the size, title, buttons, and button functions of your choosing. You can even modify a button's appearance and data, such as the display name and lore, with just a few clicks. However, we understand that this feature may be somewhat complicated to comprehend. As such, we will provide a step-by-step review of the process in this section.**
<br><br><br><br><br><br>

# Set the Size
To begin with, the initial step involves determining the dimensions of the menu. The dimensions can be set in multiples of 9, with options ranging from 9 up to 54. Specifically, the available size options are 9, 18, 27, 36, 45, and 54. It is important to note that resizing the menu to a smaller size, particularly if a custom GUI is already in place, may result in the permanent deletion of the content of the items within the corresponding slot that has been decreased. To modify the size, first click on the item named "Set Size," then an anvil GUI should appear. Type in the size in the input field and then click on the output item which should confirm your input.

![image](https://user-images.githubusercontent.com/125222015/223920344-e5057aa9-ac17-4ffd-89f5-f0b4b8011ca7.png)
![image](https://user-images.githubusercontent.com/125222015/223920489-e39aa0c8-73f4-47aa-99af-d53011b77ed3.png)
<br><br><br><br><br><br>

# Set Title 
Moving on to the next step, it involves assigning a title of your preference to the GUI. It is noteworthy that, as of the current version, gradients or hexadecimal colors are not supported for any part of the text within this plugin. However, these features will be available in a forthcoming version. To set a custom title, all you need to do is click on the designated button, which should prompt you to enter the desired title in the chat.
![image](https://user-images.githubusercontent.com/125222015/223921009-50d48663-cc62-4246-b874-372ef9e6f25e.png)
![image](https://user-images.githubusercontent.com/125222015/223923621-32381040-37fd-4f87-ab1a-614d5effc624.png)
<br><br><br><br><br><br>

# GUI Preview
The next step in the process involves selecting the desired items and configuring them as buttons for the GUI. It is important to note that this step pertains solely to the preview, and not the functionality of the GUI. This option grants the user the freedom to create a preview that meets their specific requirements. To illustrate, we will demonstrate the creation of a Rainbow GUI for the display items, and select player heads with vault skin as the storage options. Additionally, the GUI will feature a button to exit the inventory, as well as another button that returns the user to the claim's GUI.

![image](https://user-images.githubusercontent.com/125222015/223926259-c9e8b9a6-6b9c-41af-ab9d-a437affab3ed.png)
![image](https://user-images.githubusercontent.com/125222015/224195403-79c7d1ee-0407-4e31-9322-ce4d10b57349.png)

After generating the GUI preview, the subsequent step involves selecting the desired functionality. To achieve this, simply close the inventory, which will trigger the claim preset menu to appear again.
<br><br><br><br><br><br>

# GUI Function
The following step is crucial as it defines the underlying behavior of the GUI. It enables you to specify the actions to be performed upon certain clicks in the inventory. Upon clicking the 'GUI Function' button, a duplicate of the GUI preview will be displayed, but its content cannot be modified. Instead, clicking on it prompts the user to perform various actions.

## Selecting a Function
To assign a function to the selected button, simply left-click on it. This will open a new graphical user interface (GUI), where you will be prompted to select the desired type of action. 
<br><br>

_a menu similar to this one should be opened up next._
![image](https://user-images.githubusercontent.com/125222015/224874096-0f2cb27b-a064-4f10-ae6d-10a801cf5d25.png)
<br><br>
## Types of Functions
### Select Storage
This is a function that enables you to choose which storage will open upon clicking the designated button. Activating this function will prompt a new GUI to appear, presenting the available storage options for the chosen claim preset.
![image](https://user-images.githubusercontent.com/125222015/224875497-004fd2fc-1687-403a-bc7c-72fc3316903b.png)
<br>
### Claim GUI
This function will redirect the user to their claim's GUI, providing a convenient means for users to return to the main menu without having to manually input the command again.
### Close
As its name suggests, selecting this option will simply close the currently open GUI.
### None
If you wish to detach a previously assigned function from this button, selecting this option will effectively remove any associated function.
<br><br><br>
## Edit the Display Item
If you do not have access to an Item Editor plugin, don't worry - we have a solution! While we may not offer a comprehensive item editor system, we do provide the ability to make adjustments to the display name and lore. To access this system, simply hold Shift and Left-Click on the item you wish to modify. This will prompt the editor GUI to appear which, resembling something like the following:

![image](https://user-images.githubusercontent.com/125222015/224887155-108c2d0d-d2fe-4e11-aeb2-03bb78b24b81.png)

<br>
**The first slot should show a copy of what the item currently looks like.**
<br><br>

### Changing the Display Name

![Imgur](https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExOGZkZWEyMzlmY2M4N2M1MjRjMmNiMzVhM2YxNzBiNTNkNWZlZTJmYiZjdD1n/pK00vcw8jEmoTPcQHG/giphy-downsized-large.gif)

### Adding a Line
To insert a new line in an item's lore, you can navigate the available lines by left-clicking and choosing the desired location for the new line. Similarly, you can move upwards by right-clicking. To add the new line, simply hold down the shift key and left-click. This will prompt a text input field where you can type in the desired content for the new line.

![addLine](https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExYjUzOWU3ZWUzN2Q2MDE5ZTExMzI4MzBlMGY5YjA0N2MzMDAzOTE2OCZjdD1n/diioIeTf6dBlEMccKN/giphy.gif)

### Remove a Line
To remove a line from the item's lore, simply navigate through the line you want to remove by left-clicking to go up and right-clicking to go down. To delete the line, hold shift and left-click.

![removeLine](https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExMDM5NzAwMmFhZmZmZjJlMDMwZDdlMjkwYTg4M2ZmNGVhMDQ0NWM1ZiZjdD1n/XIVXah3y8uwEslK9hq/giphy.gif)

### Edit Line
To modify an existing line in the item's lore, simply navigate to the desired line by left-clicking to move upwards or right-clicking to move downwards. Once you have located the line you wish to edit, hold down the shift key and left-click to enter edit mode and make the desired changes.

![editLine](https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExZTBjMGE1NmQ4ZTdjNGFiZTdjMjQzNGQxMjgwMTNhOTQ4ZmEzZjNhYyZjdD1n/ke1bCvarPN4xeLTr6S/giphy-downsized-large.gif)
<br><br>
## Set Permission
If you have assigned a function to a particular button, you can also assign a permission to it. This means that users will be required to possess the designated permission to execute the function. To assign a permission, simply right-click on the button, and a prompt will appear asking you to input the permission in the chat. It is important to note that certain plugins, such as CMI or Essentials, which manage chat, may recognize your permission as a link and potentially truncate it. Therefore, it is recommended to ensure that you have the appropriate permissions or OP status to circumvent this limitation.
<br><br><br><br><br><br>

# Copy New Storages
Exercise caution when using the Copy New Storage button. This function copies any new storage created and adds it to a user's claim's storages, even if it does not already exist on the claim. To prevent users from retaining additional storages, this button should be set to false.