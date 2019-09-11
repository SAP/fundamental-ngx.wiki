## Angular 8 Support
* Define and Implement Strategy for supporting multiple angular versions
* Test with [Ivy](https://blog.angular.io/a-plan-for-version-8-0-and-ivy-b3318dfc19f7)(Angular's next-generation compilation and rendering pipeline) enabled
* pipeline updates
* create an archived branch for Angular 7 and document what the scope of supporting older angular versions - we can achieve by releasing a minor version with angular 7 and the minor versions after would be supporting angular 8. This will allow us to fix issues the last minor version with angular 7. Examples(it is not final and the example just illustrate the idea:
  * `@fundamental-ngx/core` 0.10 - last version with Angular 7
  * `@fundamental-ngx/core` 0.11 - first version with Angular 8
...
  * `@fundamental-ngx/core` 0.15 - last version with Angular 8
  * `@fundamental-ngx/core` 0.16 - first version with Angular 9

## `fundamental-styles` self-contained files version `0.2`
* issue to track what needs to be done and progress - [#1234](https://github.com/SAP/fundamental-ngx/issues/1234)
* remove from `angular.json` importing the file `fundamental-styles.min.css`
* include the corresponding css file in each component/directive
* update documentation and wiki
* theming support

## Prefix all the component module (and component) names with `Fd`
* prefix each module (and components) name with `Fd`
* document the breaking changes

## Less Disruptive Features
* Form controls state support
* Accessibility
* Shell-bar and Side Navigation refactoring
* reactive form testing

## Communication Strategy for all the disruptive changes
* Here are the list of the topics we need to cover
  * new package(s) name/structure
  * MetaUI
  * Angular version support - what will be supported in each version; manage the expectations
  * module name prefix
  * self-contained styling from `fundamental-styles`
  * theming explained
  * who should be involved
* Motivation; Reasons for doing all the changes - we should try to explain in details why we are doing those; why all this is important;
  * preparing for Ivy - why

* Options for communications
  * Review and update documentation
  * create short video explaining the changes
  * organize a special demo
  * wiki/email/blog/social media
  * CoP

## Action Items/Questions:
* shall we assign champions per topic? - maybe scrum master can do that?
* think about which feature should be done in which release
* Workshop needed - do we need to have a workshop where we would need to brainstorm more(maybe bring Jedrzej in Mtl if possible)
* Learning needed - are there topics that we need to learn; read; understand more
* Identify and breakdown tasks
* when shall we target the new design/logo
* Ideas and topics for future releases