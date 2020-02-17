# Button Group

## Summary

The radio button group follows the same principles like [CheckxoxGroup](https://github.com/SAP/fundamental-ngx/wiki/Platform:-CheckboxGroup-Technical-Design).


## Example

We will follow the same signature like CheckboxGroup both with list bindings as well as with `<fdp-option>` 

```html
<fdp-radio-group [list]="myOptions">
</fdp-radio-group>
```

There will one small different that we need to be able to also specify the **No selection value** in case its required to show None value.

```html
<fdp-radio-group [list]="myOptions" [hasNoneValue]="true" noneValueLabel="(no selection)">
</fdp-radio-group>
```

### Bindings:

* _hasNoneValue_: Tells the radio group we need to render_ None Value._
* _ noneValueLabel_: Provides custom label to the _none_ option.

