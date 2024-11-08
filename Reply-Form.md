<img src="https://github.com/user-attachments/assets/d6bd5a47-969f-46b0-807d-9173da6c53dd" width=500 align="right">

The script offers improvements for reply forms.

You can enable this feature in the menu checking "Change reply form"

* **Preview button and auto preview**
  * You can see the message output before posting! Images are not included.
  * Auto preview will update whenever there is no input for half a second.
* **Undo-Manager**: 
  * improved ctrl+z/ctrl+y handling!
  * adding/changing tags can now be undone/redone.
  * Whenever there is no input for half a second, a save point for undo/redo is created.
* **Autosave**: 
  * Saves the text during input and restores on reload. 
  * If you submit, the save is cleared. Otherwise, when you visit the page again, the last text is restored
  * The last timestamp of saving is shown in gray within the text box.
* **BBCode-Buttons**
  * Easy access for the available styles, including bold, underline, italic, striked, Mona/MS PGothic, small, monospace and spoiler
  * Select the text and press a button to add the style. Press the button again to remove it.
* **Color Picker** <img src="https://github.com/user-attachments/assets/c8f2a921-b931-4230-8f1a-6037969b5083" align="right"/>
  * On the right there are 24 recognizable colors. Click on a color to insert the color-tag in the message.
    * If you select text, the text will be surrounded by the color-tag when clicking the color.
    * if you click the color again, the color tag will be removed
    * if you click another color, the color tag will be updated to the new color
  * The center has 3 levers: Hue, Saturation and Brightness. 
    * The "Click to insert" will give you a preview how the color looks when posted.
    * Click the text or the color-area below to insert a tag with the chosen color
    * You can also insert or copy a hex-code below the color-field.
  * The right area has 15 slots to save custom colors
    * Right-click a color panel to save the current color from the slider-area.
    * Light-click a color panel to insert or update a color tag
    * The list is automatically saved
* **Icon Picker** <img src="https://github.com/user-attachments/assets/99eda56f-3dff-4fb2-891d-cf75b0e7a6e4" align=right width=500 />
  * The icon picker automatically loads all available icons from questden.org
  * On the left side, a search field and a list of collections are visible
    * The search will look for the icon filename. 
    * You can search multiple words at once, separated by a white space. 
    * The search also supports regular expressions.
    * You can drag the spacer between left and right area to change their size
  * On the right side, the list of icons is shown. 
    * Icons are dynamically loaded during scrolling to reduce strain on the browser.
    * Click an Icon to insert the icon code into the editor
    * To make the iconlist wider you can drag the message text field larger with the ridge at its bottom-right.
  * Icon Collections!
    * You can add icons to collections to find them easier.
    * Simply drag a selection around the icons in the icon list and drag&drop them on the collection name.
    * There is always a "Favourites" collection and a "+" button.
    * Click the "+" button to add a new collection.
    * Custom collections have a 🖉 button to edit the name and a 🗑️ button to remove them.
    * Click a collection to only show icons within the collection. Its name is then marked yellow.
    * While within a collection, the search will only consider items inside it
    * To remove an icon from the collection, select the collection and drag&drop the icon on the collection's name.