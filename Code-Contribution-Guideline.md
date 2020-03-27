### Methods and Variables naming
* public: `lowerCamelCase`. Example:  `firstName`, `addProductToShopCart()`
* private: `lowerCamelCase` with `_` prefix. Example: `_firstName`, `_addProductToShopCart()`
* Properties/Decorators: `variable declaration should starts from newline from decorator`. Example 
```typescript
/** Bad Usage */
@Input() disabled: boolean = false;

/** Good Usage */
@Input()
disabled: boolean = false;
```

### Comments
* Comments should be consistent, for methods and variables in `*.ts` files, we should add comments, directly above the commented property.
```typescript
/** Example of 1 line comment */
public firstName: string = '';

/** 
 * Example of comment with 
 * text longer than 1 line
 */
public firstName: string = '';
```
* Private variables, methods, or [Life cycle Hook Methods](https://angular.io/guide/lifecycle-hooks) Should have comment with `@hidden` annotation
```typescript
/** 
 * @hidden
 * Example of comment for cycle method, that requires some comment
 */
private _removeList(): void {}

/** @hidden */
private _propertyWithoutComment: string;
```

### Angular
* All components should have `changeDetectionStrategy.OnPush`. It improves the performance of library.

### Building component css classes
In order to build css classes for component, rules listed below must be used:
* Component has to implement both `CssClassBuilder` and OnChanges interfaces
```
export class RadioButtonComponent implements OnChanges, CssClassBuilder
```
* `buildComponentCssClass()` method must be implemented like in example

```typescript
    @applyCssClass
     /** This method is responsible for building a css class based on current state
      *  It is implementation of CssClassBuilder interface and
      *  should be used with @applyCssClass decorator
      */
    public buildComponentCssClass(): string {
        return [
            'fd-radio',
            this.compact ? 'fd-radio--compact' : '',
            this.state !== 'default' ? `is-${this.state}` : ''
        ].join(' ');
    }
```

Usage of `@applyCssClass` is recomended because it hides logic for applying classes to component.
In developer's responsibility is to provide correct order of classes, which `buildComponentCssClass` helps in.

* `ngOnChanges()` method must be implemented and the method has to call `buildComponentCssClass()`
```typescript
    /** @hidden */
    public ngOnChanges(): void {
        this.buildComponentCssClass();
        this._checkMandatoryFields();
    }
```