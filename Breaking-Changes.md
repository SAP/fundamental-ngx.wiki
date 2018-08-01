The goal of this wiki is document in details each change that bring breaking API.

### Version 0.0.11-beta breaking changes:
* fd-button input `type` has been renamed to input 'fdType' so it doesn't interfere with the native button attribute `input` with values like `submit` or `button`. If you want to create a `primary` button then you can write:

`
<button fd-button [fdType]="'primary'">My primary button</button>
`
