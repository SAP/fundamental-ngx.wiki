## Avoid of using **attribute** directives.

Why: With this kind of directives you cannot manage html markup in case of any needs.

## Use components where it's supposed to have only one element of certain type.

Why: You can manage html markup.

Example: Parent (root) components, components present only once in parent components (e.g. headers, footers, etc).

**Note**: Decide to use element or tag selector accordingly to the rules: https://angular.io/guide/accessibility#augmenting-native-elements

## Use structure directives where it's supposed to have multiple elements of the same type.

**To Do**

* [ ] Typings for the structural directives context

Why: With structural directives you can take `TemplateRef` and render it where you want in the parent's html. Or even wrap every child in additional html markup.

Example: List items.


```
/* root html */

<parent>
    <!-- Child component is the independent component by itself -->
    <child *parentItem></child>
    <!-- Child component is the independent component by itself -->
    <child *parentItem></child>
</parent>

/* parent html */

<!-- We can insert any additional html markup here -->
<ng-container *ngFor="let item of parentItems>
    <!-- We can insert any additional html markup here -->
    <ng-container [ngTemplateOutlet]="item"></ng-container>
    <!-- We can insert any additional html markup here -->

    <!-- We also can get any property of child component -->
    {{ item.component.property }}
</ng-container>
<!-- We can insert any additional html markup here -->

/* parent ts */

@ContentChildren(ParentItemDirective) parentItems;

/* parentItem ts */

// However we cannot rely on the interfaces & inject tokens here. Because if we provide certain inject koken on the child component it won't be visible here.
constuctor(@Inject(ChildComponent) public component: ChildComponent) {}
```