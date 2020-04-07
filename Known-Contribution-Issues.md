* Javascript heap out of memory - ```FATAL ERROR: Ineffective mark-compacts near heap limit Allocation failed - JavaScript heap out of memory```. Our NGX libraries are being constantly developed, so environment needs more and more size to `build` project. In case `Javascript heap out of memory` exist, thing developer can do is to increase limits of Node environment by passing `export NODE_OPTIONS=--max_old_space_size=8192` command. Of course exact `8192` can be changed to `4096` or `2048`.


* Stackblitz 0.15.1 Bug:

![image](https://user-images.githubusercontent.com/26483208/78684850-3fbca300-78f1-11ea-939e-98ad7e4ceb6c.png)

Stackblitz by default takes latest versions of peer dependencies. `fundamental-ngx/core@0.15.1` version supports version 8 of angular, but versions of
```json
    "@angular/platform-browser": "9.*",
    "@angular/platform-browser-dynamic": "9.*",
```
dependencies are taken as latest, which increments `core-js` version to 3rd. Until `fundamental-ngx/core@0.16.0` is released it can be fixed by changing versions of dependencies inside `package.json` of stackblitz project.
```json
    "core-js": "3.6.4" => "2.6.9",
    ...
    "@angular/platform-browser": "9.1.0" => "8.2.13",
    "@angular/platform-browser-dynamic": "9.1.0" => "8.2.13",
```