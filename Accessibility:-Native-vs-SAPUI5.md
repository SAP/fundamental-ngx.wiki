## Preambula

We have some tickets about accessibility where the issues in that the some elements' information read **not** correctly. Accessibility team when checking components want some more information to be read than native HTML tags have by its design.

### Example

Here is the table component and the text which is read when navigating over the table cells.

### SAPUI5

![sapui5](https://i.ibb.co/GMmSH05/Screenshot-2021-10-08-at-16-25-19.png)

### NGX
![ngx](https://i.ibb.co/vdyvk8T/Screenshot-2021-10-08-at-16-25-59.png)

**Difference**: In the SAPUI5 for the cells column's header text also read every time. In the NGX it's read only when changing column. NGX's approach is based on the native HTML `<table>` tag and its accessibility.

## Question

Should we go with the native HTML tags accessibility or we need to add additional information to be read as in the SAPUI5?

Pros of SAPUI5:
* Better explanations

Cons of SAPUI5:
* Hidden elements with additional accessibility information should be placed in the template somehow and referenced by the `aria-labelledby`, `aria-describedby`. A lot of work to be done.

Pros of NGX:
* Fully derives native HTML tags accessibility how it's designed by W3.
* Nothing to rework.

Cons of NGX:
* Nothing.
