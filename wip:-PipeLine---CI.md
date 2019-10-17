## Merging To Master
To include every single change into master, you need to create Pull Request from Your branch to master. After whole pipe, the *-rc. version is incremented.

When branch is accepted, all of the commits are squashed this branch is merged to master.

After merging to master, the [travis](https://travis-ci.org/SAP/fundamental-ngx) is triggered and runs `./ci-scripts/publish.sh` script, which triggers in order(The rest is automatically):
1. `npm run std-version -- --prerelease rc --no-verify` (This command increments the version of libraries)
2. `git push --follow-tags ** (This command pushes new tags with incremented version to github)
3. The libraries are built
4. All of the packages (so far `core` and `platform`) are published to npm with `prerelease` tag  

Then the changes are presented in [fundamental-ngx](npmjs.com/package/@fundamental-ngx/core) as `prerelease` tag and Also are merged to master branch.


## Deploy
When it's time to deploy it's only about running `npm run release`, then (The rest is automatically):
1. After some checks the temporary branch is created.
2. Creating of temporary branch, thanks to travis, triggers `./ci-scripts/publish.sh` script.
3. Temporary Branch is removed
4. Release tag is added (`npm run std-version`) so for example (0.12.0-rc.30 is changed to 0.12.0)
5. The branch with tags is pushed to github
6. The libraries are built
7. All of packages (`core` / `platform`) are published to npm with `public` tag
8. Documentation pages are deployed. 

Then new version is available on npm. On running `npm i @fundamental-ngx/core`, the version of package is the new one. New documentation page is also refreshed.



## Comments

@Frank 
 * when merging to master and runing standard version is it reading commit messages to decide if it should show feat or fix or it is using PR title? 
 * I would also mention some timing as yesterday we discuss this with Deno, where our team was asking we merged to master but we where waiting couple hours to see it in the pre-release. 
   * I would mention here, once its merged to master, and CI trigers the build, we have only 2 processes or something for the CI and we need to share with other SAP teams that are also building
   * I would also stress that it takes longer if you dont consolidate your commit locally and push all once, because once you create PR, and you keep pushing 20 different comits instead of single one, it triggers CI build and of course it post-pone possible pre-release tasks
 * We can probably merge this with CONTRIBUTION.md ? I think have have PR there. 
  * I would also provide link and tell how to get to the CI and check the status if somebody is not really patient, so they know what is in the queue.  
 