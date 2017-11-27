### Requirements:
 - Zenhub: https://www.zenhub.com/
```
Here is the list of issues: https://github.com/iosifnicolae2/unitbv_backend/wiki/_new#boards
Please resolve issues that are important(left,top issues are the most important ones).
```
#### Configure `Github for Desktop`:
  - File > Add local repository `CTRL+O`
  - Select the folder where is stored your repository(`workspace/unitbv_backend`)
  - click `Fetch origin`

1. Move the issue that you want to resolve from `Backlog` to the current week list: https://tppr.me/IhOH
2. Assign the issue that you want to solve: https://tppr.me/5Ycdc
3. Set an estimate for your issue: https://tppr.me/yipRE
4. Start Toggle when you start working on that issue: https://tppr.me/mMP23
5. Checkout the `master` branch: https://tppr.me/4zqOu
6. Click `Fetch origin`: https://tppr.me/w2JYe
7. Pull latest changes from `master` branch(if are available the `Fetch origin` button will be changed to `Pull changes`)
8. Create a new branch: `Branch > New branch`(or Ctrl + Shift + N):
   - You must use the following convention for branches name(`IMPORTANT!`):
      - Branch name must contain the issue name(Ex: 12-fix-login-form).
      - Branch name must contain only lower case letters and no space

9. Start working 👍.

10. It's recommended to make some commits after you have resolved each problem from `What` section.
`IMPORTANT!`
 - Your commit message must start with the issue number(Ex: #12 Login form is fixed)
 - add a local commit: https://tppr.me/2BAq7
9. Push changes to the remote repository: https://tppr.me/M9cka
11. Now you will see your commits to the Github issue page.(Ex: https://tppr.me/wLkgk)
12. Create a Pull request(PR): 
   - open `Git Bash here`(go to workspace/unitbv_backend and then right click and Git Bash here)
   - run the following command: `./scripts/convert_to_pr.sh`
   - Write the issue number
   - open the link printed on the screen: https://tppr.me/UsRHi
   - you will see a Pull request page: https://tppr.me/EFwgA where you can see what files have been changed.
13. Ask for review: https://tppr.me/ejooz
14. Merge the branch to `master`: https://tppr.me/SxtPM
15. Delete unused branch: https://tppr.me/Hw44L

 
      
