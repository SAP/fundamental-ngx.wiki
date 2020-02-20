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

<!-- Tabs with icons -->
<fdp-tab-list [selectedTabName]="'peachTab'" (tabSelect)="onTabSelect($event)">
    <fdp-tab (click)="onClickApple()" [icon]="apple-icon"
        [name]="'apple'" [id]="appleTab">Apple</fdp-tab>
    <fdp-tab (click)="onClickBanana()" [icon]="banana-icon"
        [name]="'banana'" [id]="bananaTab">Banana</fdp-tab>
    <fdp-tab (click)="onClickOrange()" [icon]="orange-icon"
        [name]="'orange'" [id]="orangeTab">Orange</fdp-tab>
    <fdp-tab (click)="onClickPeach()" [icon]="peach-icon"
        [name]="'peach'" [id]="peachTab">Peach</fdp-tab>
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

#### `icon: string`

Icon class name. If present, the icon class name will be used to add an icon along side the tab label.


### Event Bindings

#### `click`

Event emitted on click of tab element.

### Content Projection

The string provided within the Tab component tags will be used as the tab label.

## Notes
