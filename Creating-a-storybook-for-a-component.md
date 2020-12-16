# If component Does not Exist
## Step 1: Create a new folder with your component name

Under src > stories, Create a new folder with your component name

## Step 2: Add typescript file
add a file in the folder being `componentName.stories.ts`
Add : 
`
import { moduleMetadata } from '@storybook/angular';
import { withKnobs, boolean, text, number } from '@storybook/addon-knobs';
import { withA11y } from '@storybook/addon-a11y';
import { RouterModule } from '@angular/router';

import { RtlService } from 'libs/core/src/lib/utils/services/rtl.service';
import { ComponentName, ModuleNameForComponent } from 'libs/core/src/lib/componentName/public_api';

export default {
    title: 'Fd breadcrumb',
    component: BreadcrumbComponent,
    moduleMetadata: moduleMetadata,
    decorators: [
        withKnobs,
        withA11y,
        moduleMetadata({
            imports: [dependenciesForComponent, ModuleNameForComponent],
            declarations: [],
            providers: [RtlService]
        })
    ]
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