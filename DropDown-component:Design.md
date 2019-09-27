 ## Signature:
### Dropdown component with various attributes:

```html
<fdp-select 
        #menuData 
        [btnType]='default|noborder|regular'
        [glyph]='filter' 
        [compact]='true|false'
        [(value)]="selectedvalue"
        [disabled]='true|false'>
</fdp-select>
``

where,

`#menuData` is a local reference variable which consists of items of type MenuItems or MenuGroup. 
* MenuItems consists of: 
    * `label`- the name of the item. (Required)
    * `selectable`- menu item selectable. If item is selectable, then it will display selected/non-selected state when toggled. (Optional)
    * `selected`- if this item is selected. (Optional)
    * `icon`- icon to display in front of the menu label. (Optional)
    * `secondaryIcon`- another icon to display at the other end of the item. (Optional)
    * `disabled`- if this item is to appear in disabled state. (Optional)
    * `callback()`- the function to be called when this item is clicked. Could navigate to another page or do any other action. (Required)

* MenuGroup consists of: 
    * `label`- the name of the group header. (Optional)
    * `icon`- icon to display for all items part of this group. (Optional)
    * `children`- all the MenuItems that are part of this group. (Required)


`scrolling` specifies if the menu should scroll

`scrollLimit` specifies the number of items to be displayed after which scrolling begins

`width` specifies the maximum width the Menu should take. Minimum width is 192px.

An example of how `menuData` would look like is:
```
const data = [{
        label: 'First Item',
        icon: 'sap-icon--vehicle-repair',
        secondaryIcon: 'sap-icon--grid',
        callback: () => {
          alert("First");
        }
      }, {
        label: 'Group 1',
        children: [
           {
              label: 'Item 1 in Group 1',
              disabled: true,
              callback: () => {
                alert("Item 1 in Group 1 called");
              }
           },
           {
              label: 'Item 2 in Group 1',
              callback: () => {
                alert('Item 2 in Group 1');
              }
           }
        ]
      }, {
        label: 'Third Item',
        selectable: true,
        selected: true,
        callback: () => {
          alert("Third");
        }
      }];
```