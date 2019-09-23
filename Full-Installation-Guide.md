

For an existing Angular application,

1. **Install Fundamental-ngx.**

    ```
    npm install --save @fundamental-ngx/core
    //For versions prior to 0.10 use fundamental-ngx

    ```

2. **Include Fundamental Styles CSS in the `styles` array of the `angular.json` file.**

    ```
    "node_modules/fundamental-styles/dist/fundamental-styles.min.css"
    ```

    _Note the path may be different if your CLI configuration is not in the root of your project directory._

3. **Configure your animations.**

    Install angular animations by running the following.
    ```
    npm install @angular/animations
    ```
    
    Once the above package is installed, import `BrowserAnimationsModule` to enable the animations.
    
    ```typescript
    import {BrowserAnimationsModule} from '@angular/platform-browser/animations';
    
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
    import { FundamentalNgxModule } from '@fundamental-ngx/core';
    //For versions prior to 0.10 use fundamental-ngx

    
    @NgModule({
        ...
        imports: [FundamentalNgxModule],
    })
    export class DemoModule { }
    ```

    To include an individual Angular Fundamental component in your application, you only need to import the relevant module.

    For example, to use Toggles, add the following import to your main application module.

    ```javascript
    import { ToggleModule } from '@fundamental-ngx/core';

    //For versions prior to 0.10 use fundamental-ngx

    
    @NgModule({
        ...
        imports: [ToggleModule],
    })
     export class DemoModule { }
    ```

4. **Add the component to your HTML.**

    ```html
    <fd-toggle [size]="'l'" [(checked)]="checked">Large Toggle</fd-toggle>
    ```
