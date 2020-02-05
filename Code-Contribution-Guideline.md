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

