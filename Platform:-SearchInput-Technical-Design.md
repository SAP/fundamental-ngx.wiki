# Search Input Component

## Summary

The Search Input component provides a user interface for keyword searching. It consists of an "input field", where the user can input her search term, a "search button", to allow the user to initate a search action, and a "dropdown menu", which allows selection of suggested search terms. Optionaly, there can be a "category dropdown menu", to allow the user to add category context to their search.

The input field will have "clear" input button, represented by a cancel ("X") icon.


## Design

```html
<fdp-search-input
    [placeholder]="'Search'"
    [dropdownValues]="dropdownValues"
    [inputText]="inputText"
    [size]="'medium'"
    [categoryValues]="categoryValues"
    [categoryLabel]="'Category'"
    [isLoading]="loading"
    (inputChange)="onInputChange($event)"
    (searchSubmit)="onSearchSubmit($event)"
    (cancelSearch)="onCancelSearch()">
</fdp-search-input>
```

### Property Bindings

#### `placeholder: string`

The "placeholder" property allows the user to set the "placeholder" text for the input field.

#### `dropdownValues: string[]`

The "dropdownValues" property accepts an array of strings, and uses these values to populate the dropdown menu of suggested search terms.

#### `inputText: string`

The "inputText" property sets the value of the input field.

#### `size: string`

The "size" property sets the vertical height of the search input component. There are two sizes allowed: "medium" (height: 36px) and "small" (height: 28px).

This is an optional field. If it is not set it will default to "medium".

Default value: "medium"

#### `categoryValues: string[]`

The "categoryValues" property is an array of strings which are used to populate the dropdown menu for category selection.

If the "categoryValues" property is set, then the category button and dropdown menu will be displayed next to the input text field. If the "categoryValues" property is null, undefined or the length of the array is zero then the category button will not be displayed.

#### `categoryLabel: string`

The "categoryLabel" property is a string value which sets the initial text of the category button.

#### `hideCategoryLabel: boolean`

The user has the option of hiding the category label by setting the "hideCategoryLabel" property to "true". With "hideCategoryLabel" true the category button will be displayed in its compact form.

#### `isLoading: boolean`

The "isLoading" property, when set to "true", will put the component in a loading state. In the loading state, the search button icon will be replaced by a loading icon. When the user hovers over the search button, while in loading state, the loading icon will turn into a cancel icon.

Clicking on the search button with the cancel icon will emit a `cancelSearch` event, and the icon will turn back to a searcg icon.

---

### Event Bindings

#### `inputChange: EventEmitter<SearchInput>`

The "inputChange" event binding emits an event with a SearchInput payload, whenever the user types (or deletes) a character in the input field.

A "inputChange" event is also emitted when the category selector is changed, and when the user "clears" the input field.

#### `searchSubmit: EventEmitter<SearchInput>`

The "searchSubmit" event binding emits an event with a SearchInput payload whenever the user clicks on the search button, or when the user hits enter in the input field.

If the input field is empty, a "searchSubmit" event will not be emitted.

####  `cancelSearch: EventEmitter<void>`

The "cancelSearch" event binding emits an event whenever the user clicks on the search button with a cancel icon, which the component is in loading state.

---

### Two-Way Bindings

N/A

---

### Content Projection

N/A

---

### Interfaces

#### `SearchInput`

```ts
export interface SearchInput {
    text: string;
    category: string;
}
```

---

### Related Modules

The following components and/or directives from `@fundamental-ngx/core` will be used:

* [ComboboxComponent](https://sap.github.io/fundamental-ngx/combobox)
* [PopoverComponent](https://sap.github.io/fundamental-ngx/popover)
* [MenuComponent](https://sap.github.io/fundamental-ngx/menu)

### Additional Notes

---

## Questions

* Does clicking on the "clear input" button reset the category selection?
* Let's rename `dropdownValues` to `list` and have this common across all components that accepts list of values. We dont need follow the same path as `core`. Otherwise `Combo` 
* size should not be a string but we will create a type e.g.: 

```ts
   export type SearchInptSize = 'small' | 'big' ...
```

* This component will deal with large number data and we need to comeup with better handling 'DataSource'
  * This can be done in the next round
* We need to standardize on naming espetially when this will be part of the form, FormField, where components needs to inherit common behavior
   * Each input field needs to have `value`, where in this case `value` can be represented with current `inputText`. If we rename this `inputfield` to value to represent currently set value inside the control it will better capture common approach we need to apply to all component
* We cannot skip handling complex object objects. How are they going to be handled? 


## Comments