## Supporting internationalization and localization

The following points must be noted when trying to support i18n:

1.  **Do not provide i18n markers in platform library unless there is an unavoidable use case**. (For example, textarea’s counter has a counter message to show exceeded characters like `10 characters remaining` which is tightly bound to platform library's implementation logic)
2.  In the case where some texts are being provided in the library itself, do the following: 
   *  **Identify if the element to be marked with i18n is used as a default label** (For example, radio buttons, checkboxes, select components can have a `No Selection` label other than the actual options; this label can be a default string provided in the lib or can come from the user). 
> If a default label is coming from the lib when user does not provide any custom label, i18n marker will be added in the lib(more in sub-point 2). 

> If the label is coming from the user, then application user can prefix the i18n attribute with the input label and provide the label as a string binding like so:

``` html
<fdp-select 
    i18n-noSelectionLabel 
    noSelectionLabel="None Selected">
</fdp-select>
```

   * **When i18n marker is added in the lib, provide an angular schematic** that extracts all platform library related translations  and automatically places these translations to the corresponding language files in the application’s translation files when applications add or update platform library with `ng add @ngx/platform`(also ng update). 
The following are the special case components identified:

    Special case components(needs to be revisited):
    · On behalf of
    · Textarea
    · Datepicker(solution already in core)
    · File uploader
    · Upload collection
    · Pagination
    Other components where this can be applied is data table, supplier chooser.

3.  **Use declarative approach**, modify design for existing components such that they can **handle values being given both in code as an array of objects**(or gets fetched through db/server), **and as individual items through template**, such as `fdp-radio-group` and individual `fdp-radio-button`s. In the latter case, i18n support is provided by using markers in the normal fashion. In the former case, translated strings are expected from the backend db/server and therefore, no markers are provided.
    
**Individual items:** i18n markers can be placed by application developers like shown below:
``` html
<fdp-radio-group
            [id]="'radio1'"
            [name]="'radio1'"
            [value]="'March'"
            [(ngModel)]="favoriteMonth">
            <fdp-radio-button i18n="@@jan" [value]="'January'" [disabled]="true">
                {{ 'January' }}
            </fdp-radio-button>
            <fdp-radio-button i18n="@@feb" [value]="'February'">
                {{ 'February' }}
            </fdp-radio-button>
            <fdp-radio-button i18n="@@march" [value]="'March'">
                {{ 'March' }}
            </fdp-radio-button>
            <fdp-radio-button i18n="@@april" [value]="'April'">
                {{ 'April' }}
            </fdp-radio-button>
</fdp-radio-group>
```

**As a list**: application team’s responsibility to pass translated values to the list. No i18n markers will be placed.
``` html
<fdp-radio-group
            [id]="'radio1'"
            [name]="'radio1'"
            [list]="seasons"
            [value]="'Summer'"
            formControlName="example1">
</fdp-radio-group>
```
Note: The decision on which components should take the declarative approach in terms of individual items vs an array of objects must happen on a per-component basis. For a component like List, we expect it to have any number of items, usually being populated from a backend db/server. In this case, we need to support both individual items and array of objects. But, for a component like Menu, we expect it to have a limited number of items which will be directly input from the user rather than coming from a backend. Here, providing support only for individual items is sufficient. 

    Components requiring design change:
    · ActionBar
    · Shellbar
    · Process Flow
    · Select
    · Combobox
    · Multicombobox
    · Datepicker
    · Icon tabs
    · List
4.  For Forms, we follow the current approach in platform for when validation strings appear in typescript(providing translated strings through the input `i18strings` for error messages), and leave it to the application user for template translations(by using `i18n` markers)


##From Sushma:

1).On behalf of bar is not part of fundamental-ngx so we can remove from this list.

2). As discussed Menu the only declarative approach because of not holding 100 no.of items the same as the Action bar,Icon tabs.

3).For Forms validation can we have sample code attached which Frank presented it will help to understand the point? Same as how we have for declarative and imperative approaches here.

4).Can we have related title, Our blog is providing guidance for developers and users what exactly is happing.
     Ex: i18n Guidelines etc.(We can check with Manju, Manav, Frank on this.)

Rest looks good.