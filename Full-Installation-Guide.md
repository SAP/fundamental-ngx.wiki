The motivation behind this wiki is to advice what steps need to be done in order to start using `Fundamental Library for Angular`.

It is applicable for an existing Angular application. In case you want to create a new application from scratch you can use [@angular/cli](https://cli.angular.io/).

# Install fundamental-ngx/core

1. **Installing with angular-cli**

    ```
    ng add @fundamental-ngx/core
    // For versions prior to 0.10 use fundamental-ngx (ng add fundamental-ngx)
    // Currently intended for npm versions lower than 7.x.x
    ```

2. **Installing without angular-cli**

    ```
    npm install --save @fundamental-ngx/core
    // For versions prior to 0.10 use fundamental-ngx:
    // (npm install --save fundamental-ngx)
    ```

    **For fundamental-ngx version 0.16.\* or higher - The fonts and the icons must be added to your project separately.Fonts and icons can be found at [@sap-theming/theming-base-content](https://github.com/SAP/theming-base-content).**
    ```
    Add the following to your css (e.g. styles.scss):

    @font-face {
     font-family: '72';
     src: url('~@sap-theming/theming-base-content/content/Base/baseLib/baseTheme/fonts/72-Regular-full.woff') format('woff');
     font-weight: normal;
     font-style: normal;
    }

    @font-face {
     font-family: '72';
     src: url('~@sap-theming/theming-base-content/content/Base/baseLib/baseTheme/fonts/72-Light.woff') format('woff');
     font-weight: 300;
     font-style: normal;
    }

    @font-face {
     font-family: '72';
     src: url('~@sap-theming/theming-base-content/content/Base/baseLib/baseTheme/fonts/72-Bold.woff') format('woff');
     font-weight: 700;
     font-style: normal;
    }

    @font-face {
     font-family: 'SAP-icons';
     src: url('~@sap-theming/theming-base-content/content/Base/baseLib/baseTheme/fonts/SAP-icons.woff') format('woff');
     font-weight: normal;
     font-style: normal;
    }

    @font-face {
     font-family: 'BusinessSuiteInAppSymbols';
     src: url('~@sap-theming/theming-base-content/content/Base/baseLib/baseTheme/fonts/BusinessSuiteInAppSymbols.woff') format('woff');
     font-weight: normal;
     font-style: normal;
    }

    @font-face {
     font-family: 'SAP-icons-TNT';
     src: url('~@sap-theming/theming-base-content/content/Base/baseLib/baseTheme/fonts/SAP-icons-TNT.woff') format('woff');
     font-weight: normal;
     font-style: normal;
    }
    ```

    **In the `styles` array of the `angular.json` file add:**
    ```
    "node_modules/fundamental-styles/dist/icon.css"
    // For ngx with version lower than 0.12.0, add "node_modules/fundamental-styles/dist/fundamental-styles.min.css"
    ```

    **Configure your animations.**

    Install angular animations by running the following.

    ```
    npm install @angular/animations
    ```
    
    Once the above package is installed, open `app.module.ts` and import `BrowserAnimationsModule` to enable the animations:
    
    ```typescript
    import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
    
    @NgModule({
      ...
      imports: [BrowserAnimationsModule],
      ...
    })
    export class DemoModule { }
    ```
    
    Alternatively, you can disable the animations by importing `NoopAnimationsModule` instead.

3. **Import the modules you want to use.**

    To add the entire library, add the following import to your main application module.

    ```javascript
    import { FundamentalNgxCoreModule } from '@fundamental-ngx/core';
    // For versions prior to 0.10 use:
    // import { FundamentalNgxModule } from 'fundamental-ngx';

    
    @NgModule({
        ...
        imports: [FundamentalNgxCoreModule],
        // for versions prior to 0.10 use instead:
        // imports: [FundamentalNgxModule],
    })
    export class DemoModule { }
    ```

    To include an individual Angular Fundamental component in your application, you only need to import the relevant module.

    For example, to use Checkboxes, add the following import to your main application module.

    ```javascript
    import { CheckboxModule } from '@fundamental-ngx/core';

    //For versions prior to 0.10 use fundamental-ngx package

    
    @NgModule({
        ...
        imports: [CheckboxModule],
    })
     export class DemoModule { }
    ```

4. **Add the component to your HTML.**

    ```html
    <fd-checkbox label="Fundamental Ngx Checkbox"></fd-checkbox>
    ```
   For more sample codes, please check out [@Fundamental-NGX/Core](https://sap.github.io/fundamental-ngx/#/core/home). E.g. [Moment Datetime Adapter](https://sap.github.io/fundamental-ngx/#/core/moment-datetime-adapter).


# Install fundamental-ngx/platform

1. **Installing with angular-cli**

    ```
    ng add @fundamental-ngx/platform
    // For versions prior to 0.10 use fundamental-ngx (ng add fundamental-ngx)
    // Currently intended for npm versions lower than 7.x.x
    ```
    
2. **Installing without angular-cli**

    ```
    npm install --save @fundamental-ngx/platform
    // For versions prior to 0.10 use fundamental-ngx:
    // (npm install --save fundamental-ngx)
    ```
    
3. **Installing dependent library**

    Install @fundamental-ngx/core according to the steps above.  

4. **Import the modules you want to use.**
    
    To add the entire library, add the following import to your main application module.

    ```javascript

    import { FundamentalNgxPlatformModule } from '@fundamental-ngx/platform';

    @NgModule({
        ...
        imports: [FundamentalNgxPlatformModule],
    })
    export class DemoModule { }
    ```

    To include an individual Angular Fundamental component in your application, you only need to import the relevant module.

    For example, to use Link, add the following import to your main application module.

    ```javascript
    import { PlatformLinkModule } from '@fundamental-ngx/platform';
    ```

    Note: Be careful while importing the entire `FundamentalNgxPlatformModule` as it loads all modules; we recommend to only import relevant modules as needed.

    For models prior to 0.11.1 use `fundamental-ngx`

    ```javascript
    import { PlatformLinkModule } from '@fundamental-ngx/platform';

    @NgModule({
        ...
        imports: [PlatformLinkModule],
    })
    export class DemoModule { }
    ```
    
5. **Add the component to your HTML**
    
    ```html 
    <fdp-link [href]="'http://www.google.com'" [title]="'Extra info as tooltip text and aria-label'">
        Standard Link
    </fdp-link>
    ```

## <a name="jest"></a>Using Jest in the host application

If you're using Jest with [`jest-preset-angular`](https://www.npmjs.com/package/jest-preset-angular) you may see the following errors:

```bash
Unexpected value 'FundamentalNgxCoreModule' imported by the module 'DynamicTestModule'. Please add an @NgModule annotation.
```

This is happens because we publish library compiled with Template Engine (not Ivy) and NGCC doesn't compile it correctly because of settings in the preset.

To fix such errors please add this to your `package.json` and reinstall npm packages.

```json
"postinstall-ivy": "ngcc --properties es2015 browser module main --first-only --create-ivy-entry-points",
"postinstall-ivy-umd": "ngcc --properties main --create-ivy-entry-points",
"postinstall": "npm run postinstall-ivy && npm run postinstall-ivy-umd"
```