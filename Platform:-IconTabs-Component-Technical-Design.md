# IconTabs

## Summary

The IconTabs component is a component used for navigation or for switching partial page views by clicking on a set of tabs. Tabs are aligned horizontally across a fixed width. If there are more tabs than the available horizontal width, then an "overflow" button appears allowing selection of unseen tabs via a dropdown menu.

## Example

```html
<!-- Basic Tabs -->
<fdp-tab-list [selectedTabIndex]="0" (tabSelect)="onTabSelect($event)">
    <fdp-tab (click)="onClickApple()" [id]="appleTab">Apple</fdp-tab>
    <fdp-tab (click)="onClickBanana()" [id]="bananaTab">Banana</fdp-tab>
    <fdp-tab (click)="onClickOrange()" [id]="orangeTab">Orange</fdp-tab>
    <fdp-tab (click)="onClickPeach()" [id]="peachTab" [disabled]="true">Peach</fdp-tab>
</fdp-tab-list>

<!-- Tabs with icons and counters -->
<fdp-tab-list [selectedTabName]="'peachTab'" (tabSelect)="onTabSelect($event)">
    <fdp-tab (click)="onClickApple()" [name]="'apple'" [id]="appleTab">
        <fdp-tab-icon [icon]="apple-icon"></fdp-tab-icon>
        <fdp-tab-counter>4</fdp-tab-counter>
        Apple
    </fdp-tab>
    <fdp-tab (click)="onClickBanana()" [name]="'banana'" [id]="bananaTab">
        <fdp-tab-icon [icon]="banana-icon"></fdp-tab-icon>
        <fdp-tab-counter>7</fdp-tab-counter>
        Banana
    </fdp-tab>
    <fdp-tab (click)="onClickOrange()" [name]="'orange'" [id]="orangeTab">
        <fdp-tab-icon [icon]="orange-icon"></fdp-tab-icon>
        <fdp-tab-counter>2</fdp-tab-counter>
        Orange
    </fdp-tab>
</fdp-tab-list>
```

## TabList Component

The TabList component is a container for a set of Tab components. It manages which tab is currently selected, and also manages tab "overflow".

The developer should be able to set the currently selected tab either by index or tab name if tab names exist.

The TabList component needs to be able to keep track of its width in relation to the sum of widths of its child tabs and create a "overflow" menu button if there are too many tabs to fit in the available horizontal space. 

### Property Bindings

#### `selectedTabIndex: number`

Sets the current tab selection to the index number provided.

#### `selectedTabName: string`

Sets the current tab selection to the tab with provided name.

### Event Bindings

#### `tabSelect`

Event emitted when tab is selected. Returns a SelectTab object which contains the index and ID of the selected tab.

```ts
export interface SelectTab {
    // name of tab, if available
    name: string;

    // index of tab
    index: number;
}
```

## Tab Component

The Tab component is a basic tab element. It displays a label and optionally an associated icon.

### Property Bindings

#### `name: string`

A name for the tab, which will be used as an identifier for selection and as the aria-label if string content is not provided.

#### `id: string`

Element ID for tab element. Used for DOM selection.



### Event Bindings

#### `click`

Event emitted on click of tab element.

### Content Projection

The string provided within the Tab component tags will be used as the tab label.

## TabIcon Component

### Property Bindings

#### `icon: string`

Icon class name.

## TabCounter Component

### Content Projection

The string provided within the TabCounter component will be displayed as a "counter" element.

***
## i18n
Link to general support for i18n: [Supporting internationalization in ngx/platform](https://github.com/SAP/fundamental-ngx/wiki/WIP:-Internationalization-Supporting-in-@fundamental-ngx-platform)


Special Usecase: No
* `fdp-tab` can be supported normally with i18n markers:
```html
<!-- Basic Tabs -->
<fdp-tab-list [selectedTabIndex]="0" (tabSelect)="onTabSelect($event)">
    <fdp-tab i18n="@@apple" (click)="onClickApple()" [id]="appleTab">Apple</fdp-tab>
    <fdp-tab i18n="@@banana" (click)="onClickBanana()" [id]="bananaTab">Banana</fdp-tab>
    <fdp-tab i18n="@@orange" (click)="onClickOrange()" [id]="orangeTab">Orange</fdp-tab>
    <fdp-tab i18n="@@peach" (click)="onClickPeach()" [id]="peachTab" [disabled]="true">Peach</fdp-tab>
</fdp-tab-list>
```
* `fdp-tab-counter` can also be supported normally:
```html
   <fdp-tab-counter i18n="@@two">2</fdp-tab-counter>
```
Redesign Required: No
Although currently the tabs can be given as individual items only, and not as a list or array of objects, additional Icon tabs data can go into an overflow menu which then follows Menu's only-individual-items special case, so by extension, Icon Tabs also can have only individual items.

***
