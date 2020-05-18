# Shellbar

See Fundamental-NGX:Core implementation of [Shellbar](https://sap.github.io/fundamental-ngx/#/core/shellbar).


***
## i18n
Link to general support for i18n: [Supporting internationalization in ngx/platform](https://github.com/SAP/fundamental-ngx/wiki/WIP:-Internationalization-Supporting-in-@fundamental-ngx-platform)

This section talks about i18n support for core's shellbar.

Special Usecase: No

* `fd-shellbar-title` and `fd-shellbar-subtitle` can be supported as: 
```html
<fd-shellbar-title i18n="@@sbTitle">
        Corporate Portal
</fd-shellbar-title>
<fd-shellbar-subtitle i18n="@@sbSubtitle">
        Subtitle
</fd-shellbar-subtitle>
```
* `fd-shellbar-action` can be supported as: 

```html
<fd-shellbar-action
            *ngFor="let action of actions"
            [glyph]="action.glyph"
            [callback]="action.callback"
            i18n-label="@@label"
            label="action.label"
            [notificationCount]="action.notificationCount"
            i18n-notificationLabel="@@notifLabel"
            [notificationLabel]="action.notificationLabel"
        >
</fd-shellbar-action>
```

The `notificationCount` attribute can be supported by using [DecimalPipe](https://angular.io/api/common/DecimalPipe) in the lib implementation which can automatically translate numbers depending on the locale. 

Redesign Required: **Yes**

`fd-shellbar-actions` expects user menu to be provided as an array of objects. There is no way to declare these individually, thereby not following declarative approach completely.

```html
    <fd-shellbar-actions [user]="user" [userMenu]="userMenu" [closePopoverOnSelect]="true"></fd-shellbar-actions>
```

***

