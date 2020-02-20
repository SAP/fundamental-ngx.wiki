# IconTabs

## Summary

The IconTabs component is a component used for navigation or for switching partial page views by clicking on a set of tabs. Tabs are aligned horizontally across a fixed width. If there are more tabs than the available horizontal width, then an "overflow" button appears allowing selection of unseen tabs via a dropdown menu.

## Example

```html
<!-- Basic Tabs -->
<fdp-tab-list [selectedTabIndex]="0" (tabSelect)="onTabSelect($event)">
    <fdp-tab (click)="onClickApple()">Apple</fdp-tab>
    <fdp-tab (click)="onClickBanana()">Banana</fdp-tab>
    <fdp-tab (click)="onClickOrange()">Orange</fdp-tab>
    <fdp-tab (click)="onClickPeach()" [disabled]="true">Peach</fdp-tab>
</fdp-tab-list>

<!-- Tabs with icons -->
<fdp-tab-list [selectedTab]="0" (tabSelect)="onTabSelect($event)">
    <fdp-tab (click)="onClickApple()" [icon]="apple-icon">Apple</fdp-tab>
    <fdp-tab (click)="onClickBanana()" [icon]="banana-icon">Banana</fdp-tab>
    <fdp-tab (click)="onClickOrange()" [icon]="orange-icon">Orange</fdp-tab>
    <fdp-tab (click)="onClickPeach()" [icon]="peach-icon">Peach</fdp-tab>
</fdp-tab-list>
```

## TabList Component

The TabList component is a container for a set of Tab components. It manages which tab is currently selected, and also manages tab "overflow".

### Property Bindings

#### `selectedTabIndex: number`

Sets the current tab selection to the index number provided.

##
