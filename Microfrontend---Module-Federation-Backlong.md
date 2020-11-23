`Sorted by priority`

### Remove from AppShell SHellbar component functionality
  - Update AppShell lib to have only empty header and empty footer. Hidden by default
  - Remove all related to Shellbar 

### i18n 
  - Even we can use ng CLI to build the project we need to make sure that we suppport i18n compilation on the remote app
  - Probably app-shell need to pass locale down the remote apps. (Should we re-route to new lang app? 


### Angular.json extensions
  - Right now we have two json files to configure project (one local application and one used for MF). We should be able to enhace this configuration so that webpack `angular.json` is able to extend from default one. 


### Better Plugins configurations
  - Enable better production solution to keep URL of remote service aside from angular projec.


### Angular Ng6 
   - Demostrate that we can also fetch ng6 components and place it to the page
    - https://github.com/module-federation/module-federation-examples/tree/master/different-react-versions



### Plugin Bindings
  -  Enhance plugin functionlity beyong its static usage and allow application developers to to send and receive data between Host and Remote components. 


### Gitbook guidelines
   - Describe how to use our app and components and define best practices

### Schematics to configure project
   - ng add + ng generate

### Failover -  Remote module loading error 
  - Define and implement failover strategies. 
  - we can look also in here https://github.com/mizx/module-federation-examples/tree/master/self-healing 






