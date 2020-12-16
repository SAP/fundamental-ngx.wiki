# If component Does not Exist
## Step 1: Create a new folder with your component name

Under src > stories, Create a new folder with your component name

## Step 2: Add typescript file
add a file in the folder being `componentName.stories.ts`
Add : 
`
import { moduleMetadata } from '@storybook/angular';
<br>
import { withKnobs, boolean, text, number } from '@storybook/addon-knobs';
<br>
import { withA11y } from '@storybook/addon-a11y';
<br>
import { RouterModule } from '@angular/router';
<br>
import { RtlService } from 'libs/core/src/lib/utils/services/rtl.service';
<br>
import { ComponentName, ModuleNameForComponent } from 'libs/core/src/lib/componentName/public_api';

export default {
<br>
    title: 'Fd breadcrumb',
<br>
    component: BreadcrumbComponent,
<br>
    moduleMetadata: moduleMetadata,
<br>
    decorators: [
        withKnobs,
        withA11y,
<br>
        moduleMetadata({
<br>
            imports: [dependenciesForComponent, ModuleNameForComponent],
<br>
            declarations: [],
<br>
            providers: [RtlService]
<br>
        })
<br>
    ]
<br>
};
`
## Step 3: add story
<br>
`export const storyName = () => ({
<br>
template: `place example markup here`,
<br>
props: {
<br>
bindingInputName:type('propName', default)
<br>
}
<br>
});

# If component Exists
Do only step 3 of the above instructions