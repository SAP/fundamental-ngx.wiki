## Communication Strategy for all the disruptive changes
* new package(s) name
* Angular version support - what will be supported in each version; manage the expectations
* module name prefix

## Angular 8 Support
* Define and Implement Strategy for supporting multiple angular versions
* create an archived branch for Angular 7 and document what the scope of supporting older angular versions
  * maybe create and maintain different package for each angular version (e.g.

## Fundamental Styles self-contained files version `0.2`
* remove from `angular.json` importing the file `fundamental-styles.min.css`
* include the corresponding css file in each component/directive
* update documentation and wiki

## Prefix all the component module names with `Fd`
* prefix each module name with `Fd`
* document the breaking changes