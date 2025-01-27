![WIP](https://img.shields.io/badge/Path_in_the_project-WIP-8A2BE2?link=wip)


## Description
This is a table where for each row you can define some buttons.

It is used for displaying Virtual Machines, Users and Bookmarks in the project.

## The *interactive_data_table* function

### Input
- **data** (*any*, a list of dictionaries): The data to display in the table. Each dictionary inside this list should have:
   - the data of the entry
   - **buttons_disabled** (*dict*, optional): Used to tell what button (defined in the `button_settings`) is disabled for this entry in `data`.
- **refresh_data_callback** (*Callable*, default=`None`): Recommended using when pulling data from a database, more [below](#Notes). Enables the "Refresh Data" button if not `None`. A function to call when the Refresh button in the filters is pressed. It *MUST* return the same kind of list of dictionaries (like `data`). 
- **column_settings** (*any*, a dictionary): It defines how should the columns be. Each key inside the dictionary represents the column type, while its value (another dictionary) represents the various settings for that column:
   - **column_width** (*int*): The width of the column.
   - **data_name** (*str*): The name of the field in the `data` input dictionary.
- **button_settings** (*any*, a dictionary): It defines what buttons should be included for each row. Each key inside the dictionary represents the label of the button, while its value (another dictionary) represents the various settings for that button:
   - **callback** (*Callable*): The function to call when the button is pressed. It *MUST* have a parameter called `data_row`, where the row that has been clicked is placed.
   - **primary** (*bool*, default=`False`): Whether the button should have the "primary" or "secondary" style. 
   - **icon** (*str*, default=`""`): The icon (or emoji) to put before the label on the button.
   - **show_only_icon** (*bool*, default=`False`): Whether to show only the icon (if provided).
   - **help** (*str*, default=`None`): The tooltip shown when the mouse hovers on this button. If left at `None`, the tooltip is not rendered.
- **title** (*str*, default=`"Table"`): The title to display above the table.
- **clear_filters_button** (*bool*, default=`True`): Whether to display the "Clear Filters" button in the filters' menu.


### Output
This function does not return an output, but it renders a component.

## Notes
### Usage with a Database 
> [!IMPORTANT]
> It is recommended to create this function to make the application more efficient. 
> 
> Without this, each time the user writes a filter, the table makes a new request to the database.

## Usage Example
Practical example on how to use the code.

### ExampleName1
```python
# Example 1
```

### ExampleName2
```python
# Example 2
```

## Useful Links
- [Link1](https://example.com)
- [Link2](https://example.com)