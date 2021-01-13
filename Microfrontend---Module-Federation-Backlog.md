

### i18n 
  - Even we can use ng CLI to build the project we need to make sure that we support i18n compilation on the remote app
  - Probably app-shell need to pass locale down the remote apps. (Should we re-route to new lang app? 
  - note: most like angular cli fix will be required
  - acceptance: MF users should be able to use default ng cli commands to extract translations and use
  - acceptance: add sample with i18n to demo application
  - severity: blocks i18n
  - testing: CI + cypres

**Estimate:** ~ 2 month of work



### Angular.json extensions
  - Right now we have two json files to configure project (one local application and one used for MF). We should be able to enhance this configuration so that webpack `angular.json` is able to extend from default one. 
  - acceptance: custom angular builder, which is able to consume angular.json and extend it with additional options
  - severity: enhance (remove configuration duplication)
  - testing: CI. should be able to generate 2 projects, and one should be able to consume a child by extending it's config

**Estimate:** ~ 1 month of work


### Better Plugins configurations\support
  - We should start with tech spec
  - should: extend angular.json custom MF builder, to generate MF plugin.json for an application
  - Enable better production solution to keep URL of remote service aside from angular project.
  - testing: CI, cypress. ng serve MF application should run MF app and generate plugin config, and should be able to be consumed by app-shell
  - extend: https://www.npmjs.com/package/@angular-architects/module-federation

**Estimate:**: Need to discuss with 1P Team requiremenst

### Schematics to configure project
   - ng add + ng generate
   - Configure Project structure

**Estimate:** ~ 1 month of work

### Documentatation (Gitbook guidelines)
   - Describe how to use our app and components and define best practices


**Estimate:** ~ 1 month of work  





### Enable Remote Plugin to act more natively (bindings, events to comunicate with remote plugin) 
  -  Enhance plugin functionality beyond its static usage and allow application developers to to send and receive data between Host and Remote components. 
  - start: tech spec, agreed on 3rd option enhanced (components which encapsulate plugin launcher and expose API)
  - process: generate, and publish including plugin.json

**Estimate:** ~ 1 month of work  





***


## On Hold

### Angular Ng6 
   - TBD is this still required?
   - build: check MF with webpack 4?
   - Demonstrate that we can also fetch ng6 components and place it to the page
   - https://github.com/module-federation/module-federation-examples/tree/master/different-react-versions
  



# Done

### Remove from AppShell Shellbar component functionality
  - Update AppShell lib to have only empty header and empty footer. Hidden by default
  - Remove all related to Shellbar 
  - Remove `fundamental-ngx/core` from `app-shell` library dependencies (and all components which depend on it)




### Failover -  Remote module loading error 
  - Define and implement failover strategies. 
  - we can look also in here https://github.com/mizx/module-federation-examples/tree/master/self-healing 
