# Tabs Component

## Summary

Tabs organise related content so users can navigate between views within the same page.
Tabs consists of list of tab items where user can select the item which they want to view. User will have options to access these items one by one by pressing tab key and he can select particular item by space or enter key.

 Tabs enable users to scan a page and easily find what they need. Use tabs to group information into logical sections based on functionality or use case.

Tabs will be used to group related content on the same page. so that user can easily access the information without loading the different web page. 


## Design

```html
<fdp-tab-list [tabList]=“tabList” [(selectedIndex)]=“selectedtab()”>

```

### Property Bindings

#### `tabList: TabItem[]`

The "tabList" property accepts an array of TabItem, and uses these values to create the tab list.



---

### Event Bindings

#### `selectedIndexChange: EventEmitter<number>`

The "selectedIndexChange" event binding emits an event with a selected index of the tab, whenever the user clicks or press enter key or space on the particular tab item.


### Two-Way Bindings

'selectedIndex' is a two way binding for the tab selection.

---

### Content Projection

N/A

---

### Interfaces and Types

#### `Tab`

```ts

export interface Tab {
        title: string;  // specifies the tab title
        label:string;  // specifies label for each tab item
        disabled: boolean; // option for disabling the tab
        active: boolean; // user can able specify the current active tab 
        index: number; // specifies the tab index nnumber
        titleTemplate: ComplexTitle; // title would be a combination image(icon),name,counter.
        tablink: TabLink; //  option to provide the routerLink
        content:string; //  content of the tab.

}

```

#### `ComplexTitle`

```ts
export interface ComplexTitle {
    icon: string; // to specify the icon name(optional)
    counter:number; // to specify the counter option for each tab(optional)
}
```

#### `TabLink`

```ts
export interface TabLink {
    link: string;   // link for the tab for navigation using [routerLink]
    active: boolean;   // specifies routerLinkActive
}
```





