## Avoid of using **attribute** directives.

_Why_: With this kind of directives you cannot manage html markup in case of any needs.

## Use components where it's supposed to have only one component of certain type.

_Why_: You can manage html markup.

_Example_: Parent (root) components, components present only once in parent components (e.g. headers, footers, etc).

**Note**: Decide whether to use element or tag selector accordingly to the rules: https://angular.io/guide/accessibility#augmenting-native-elements

## Use structure directives where it's supposed to have multiple components of the same type.

_Why_: With structural directives you can take `TemplateRef` and render it where you want in the parent's html. Or even wrap every child in additional html markup.

_Example_: List items, repeatable used components.

```
/* root html */

<!-- I'm independent by myself -->
<button></button>

<!-- Parent component -->
<button-list>
    <!-- Child component is the independent component by itself -->
    <button *parentItem></button>
    <!-- Child component is the independent component by itself -->
    <button *parentItem></button>
</button-list>

<!-- 
     In case where child component is only for displaying some content and without any @Input()
     we even can go without child component at all, just by the using template directives and querying them in parent component
-->

/* parent html */

<!-- We can insert any additional html markup here -->
<ng-container *ngFor="let item of parentItems>
    <!-- We can insert any additional html markup here -->
    <ng-container [ngTemplateOutlet]="item.templateRef"></ng-container>

    <!-- We also can get any property of child component -->
    {{ item.component.property }}
</ng-container>

/* parent ts */

@ContentChildren(ParentItemDirective) parentItems;

/* parentItem ts */

constuctor(
  public templateRef: TemplateRef<unknown>,
  // However we cannot rely on the interfaces & inject tokens here.
  // Because if we provide certain inject token on the child component it won't be visible for the structural directive.
  @Inject(ChildComponent) public component: ChildComponent
) {}
```

### To Do

* [ ] Typings for the structural directives variables (context). Not possible due to https://github.com/angular/angular/issues/28731