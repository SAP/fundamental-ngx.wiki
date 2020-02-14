# Action Bar

## Summary

The Action Bar is a header which is located at the top of the page and contains the page title, as well as any action buttons associated with the page.

## Example
```html
<fdp-action-bar
    title="Main Title"
    description="Action bar description."
    showBackButton="true"
    [backButtonLabel]="'Go Back'"
    (backButtonClick)="onBackButtonClick()">
    <fdp-action-bar-actions>
        <button>Save</button>
        <button>Cancel</button>
    </fd-action-bar-actions>
</fdp-action-bar>
```

## ActionBar

### Property Bindings

#### `title: String`

Title for action bar.

#### `description: String`

Action bar description. The description field is optional, and will not be displayed if empty.

#### `showBackButton: Boolean`

Show/hide the action bar back button.

#### `backButtonLabel: String`

Label for back button which appears as tooltip on hover, and is used in aria-label for accessibility.

### Event Bindings

#### `backButtonClick`

This event is fired on click of "back" button.

### Content Projection

#### `fdp-action-bar-actions`

A component placeholder for display of action buttons. Can contain one or more buttons/dropdown buttons.


### Component Template

The template for this component should utilize the Fundamental Styles [example for Action Bar](https://sap.github.io/fundamental-styles/components/action-bar.html).

```html
<div class="fd-action-bar">
    <div class="fd-action-bar__back" *ngIf="showBackButton">
        <button type="button" [attr.aria-label]="{{backButtonLabel}}" class="fd-button fd-button--light fd-button--compact sap-icon--nav-back" (click)="onBackButtonClick()"></button>
    </div>
    <div class="fd-action-bar__header">
        <h3 class="fd-action-bar__title">{{title}}</h3>
        <p class="fd-action-bar__description" *ngIf="description">{{description}}</p>
    </div>
    <div class="fd-action-bar__actions">
        <ng-content selector="fdp-action-bar-actions"></ng-content>
    </div>
</div>
```

## ActionBarActions

The ActionBarActions component will need to manage overflow of the action buttons within its content, as well as responsiveness.