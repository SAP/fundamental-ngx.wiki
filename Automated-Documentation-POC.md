## Making the Switch

1. In the Docs file, everything above the `<fd-alert>` tag needs to go inside another component called AlertHeaderComponent. See Alert directory for example.
2. `<fd-alert>` should be changed to `<h2>`.
3. AlertHeaderComponent should have the old top part of the AlertDocs, and also the new `<fd-header-tabs>` component along with a router-outlet below it.
4. Routes should be re-arranged to look like the following.
```typescript
{ path: 'alert', component: AlertHeaderComponent, children: [
        { path: '', component: AlertDocsComponent},
        { path: 'api', component: ApiComponent, data: {content: API_FILES.alert}}
    ]
}
```
5. In API_FILES (under utilities), add the name of the component and list the files that should be displayed.