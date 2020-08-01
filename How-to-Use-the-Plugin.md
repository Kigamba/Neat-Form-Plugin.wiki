1. Create a new **Neat Form JSON FIle(json file)** in your **assets/json** folder as shown below

2. Open the file & start creating your Neat Form. To take advantage of the auto-complete, the following are some shortcut names that generate the large templates:

- **form** -> This generates the form JSON object with the form, rules_file & steps properties
- **widget** -> This generates the widget JSON object with the name, type & "properties" properties
- **option** -> This generates the option JSON object with the name, text & metadata properties
- **validation** -> This generates the validation JSON key-value where the value generated is an array with one JSON object having  condition & message properties
- **subject** -> This generates the subjects key-value property

## Quick Play of tutorial


![Neat form plugin Demo Quick Play](https://github.com/Kigamba/Neat-Form-Plugin/blob/master/images/gifs/screenshows-gallery.gif)


## Using auto-complete tutorial
Starting with an empty file in **assets/json** folder

1. Type **fo** and wait for the IDE to give you a suggestion. The suggestion shown should be form. Click enter and the following should be generated

    ![Form JSON Object](https://github.com/Kigamba/Neat-Form-Plugin/blob/master/images/wiki/form-live-template.png)

2. Enter the form name eg. **Student Registration Form**

3. Press enter & add the name of the rules file eg. **student_registration_rules.json**. The IDE will highlight this as an error since this file does not exist in your project in the path **student_registration_rules.json**. You should have the following

    ![Missing Rules File](https://github.com/Kigamba/Neat-Form-Plugin/blob/master/images/wiki/missing-rules-file-1.png)
    ![Missing Rules File](https://github.com/Kigamba/Neat-Form-Plugin/blob/master/images/wiki/missing-rules-file-2.png)

4. Press *Enter key* & the IDE should navigate you to the steps section. To add a step/page, press ** Ctrl + Space**. Select the JSON Object shown as below by pressing the **Enter key**

    ![Step](https://github.com/Kigamba/Neat-Form-Plugin/blob/master/images/wiki/ctrl-shift-steps-entry.png)

5. You should have something like below with at least two options - **fields** & **title** being suggested

    ![Widget Property Suggestions](https://github.com/Kigamba/Neat-Form-Plugin/blob/master/images/wiki/ctrl-shift-single-step-properties.png)

6. Navigate using your direction keys, ⬆️ ⬇️, to the **title** option and select it using the **Enter key**. Type in the title of the page/step eg. **Basic Details**. You should have something like below now

    ![Steps > Title](https://github.com/Kigamba/Neat-Form-Plugin/blob/master/images/wiki/add-missing-property-fields-2.png)


7. As you can see, the block with the **title** property has a brownish-yellow background since there is an error. If you click on the red/yellow baloon at the start of the line, you'll see the option to **Add missing property 'fields'** as shown below

    ![Missing Property Fields Baloon](https://github.com/Kigamba/Neat-Form-Plugin/blob/master/images/wiki/add-missing-property-fields.png)


8. If you click hover the mouse over the right side with the brighter brownish-yellow patch, you'll see the violation labelled **Missing required property 'fields'** as shown below

    ![Steps > Title](https://github.com/Kigamba/Neat-Form-Plugin/blob/master/images/wiki/add-missing-property-fields-2.png)

9. Add a comma & move to the next line. Press **Ctrl + Space** to view basic completion suggestions from the IDE. The following should be shown with the **fields** option

    ![Missing Property Fields Suggestion](https://github.com/Kigamba/Neat-Form-Plugin/blob/master/images/wiki/add-missing-fields-property-fields-3png.png)

10. Select the **fields** option by pressing the **Enter key**. You should have the following

    ![Fields property generated](https://github.com/Kigamba/Neat-Form-Plugin/blob/master/images/wiki/add-field-widget.png)


11. To add a form field, type *widget* and the IDE should auto-suggest widget as you type. This will look as shown below

    ![Add field widget typing suggestion](https://github.com/Kigamba/Neat-Form-Plugin/blob/master/images/wiki/add-field-widget-2.png)

12. Select the suggestion by pressing the **Enter key** and you should have the following once the widget template is generated

    ![Field widget generated](https://github.com/Kigamba/Neat-Form-Plugin/blob/master/images/wiki/add-field-widget-3.png)


13. Enter the name eg. **first_name** and press the **Enter key** to move to the next value

14. The IDE will suggest the possible **type** values as shown below.

    ![Widget type suggestions](https://github.com/Kigamba/Neat-Form-Plugin/blob/master/images/wiki/auto-complete-widget-type.png)


15. Add another widget following the steps 11-14. The widget should have the following properties **name=nick_name, type=text_input_edit_text**

    ![Add nick-name widget](https://github.com/Kigamba/Neat-Form-Plugin/blob/master/images/wiki/auto-complete-widget-type-2.png)
    ![Add nick-name widget](https://github.com/Kigamba/Neat-Form-Plugin/blob/master/images/wiki/auto-complete-widget-properties.png)

16. Add a comma & move to the next line. Click on **Ctrl + Space** keys to get suggestions of the next property. Select the **subjects* property to denote the relationship between the nick_name widget and the first_name widget. 
17. Press **Ctrl + Space** keys to get the following suggestions for the value

    ![Subjects value suggestions](https://github.com/Kigamba/Neat-Form-Plugin/blob/master/images/wiki/auto-complete-widget-references.png)


The suggestions are existing widget names



### NB: The plugin shows you errors, provides auto-complete & generates template code for some blocks. The plugin can suggest a lot more properties for an object than the ones demonstrated above. To access the available properties for an object, click on the Ctrl + Space keys