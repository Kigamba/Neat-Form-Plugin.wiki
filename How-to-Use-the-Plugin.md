1. Create a new **Neat Form JSON FIle(json file)** in your **assets/json** folder as shown below

2. Open the file & start creating your Neat Form. To take advantage of the auto-complete, the following are some shortcut names that generate the large templates:

- **form** -> This generates the form JSON object with the form, rules_file & steps properties
- **widget** -> This generates the widget JSON object with the name, type & "properties" properties
- **option** -> This generates the option JSON object with the name, text & metadata properties
- **validation** -> This generates the validation JSON key-value where the value generated is an array with one JSON object having  condition & message properties
- **subject** -> This generates the subjects key-value property


## Using auto-complete
Starting with an empty file in **assets/json** folder

1. Type **f** and wait for the IDE to give you a suggestion. The suggestion shown should be form. Click enter and the following should be generated

2. Enter the form name eg. **Student Registration Form**

3. Press enter & add the name of the rules file eg. **student_registration_rules.json**. The IDE will highlight this as an error since this file does not exist in your project in the path **student_registration_rules.json**. You should have the following


4. Press *Enter key* & the IDE should navigate you to the steps section. To add a section, press ** Ctrl + Space**. Select the JSON Object shown as below by pressing the **Enter key**

5. You should have something like below with at least two options - **fields** & **title** being suggested


6. Navigate using your direction keys, ⬆️ ⬇️, to the **title** option and select it using the **Enter key**. Type in the title of the page/step eg. **Basic Details**. You should have something like below now


7. As you can see, the block with the **title** property has a brownish-yellow background since there is an error. If you click on the red/yellow baloon at the start of the line, you'll see the option to **Add missing property 'fields'** as shown below


8. If you click hover the mouse over the right side with the brighter brownish-yellow patch, you'll see the violation labelled **Missing required property 'fields'** as shown below


9. Add a comma & move to the next line. Press **Ctrl + Space** to view basic completion suggestions from the IDE. The following should be shown with the **fields** option


10. Select the **fields** option by pressing the **Enter key**. You should have the following


11. To add a form field, type *widget* and the IDE should auto-suggest widget as you type. This will look as shown below


12. Select the suggestion by pressing the **Enter key** and you should have the following once the widget template is generated


13. Enter the name eg. **first_name** and press the **Enter key** to move to the next value

14. The IDE will suggest the possible **type** values as shown below.


15. Add another widget following the steps 11-14. The widget should have the following properties **name=nick_name, type=text_input_edit_text**

16. Add a comma & move to the next line. Click on **Ctrl + Space** keys to get suggestions of the next property. Select the **subjects* property to denote the relationship between the nick_name widget and the first_name widget. 


17. Press **Ctrl + Space** keys to get the following suggestions for the value


The suggestions are existing widget names



### NB: The plugin shows you errors, provides auto-complete & generates template code for some blocks. The plugin can suggest a lot more properties for an object than the ones demonstrated above. To access the available properties for an object, click on the Ctrl + Space keys