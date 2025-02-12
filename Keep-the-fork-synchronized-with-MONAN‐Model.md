It is very important to keep your fork synchronized with the MONAN-Model repository. Mainly before submitting a Pull Request. This avoids conflicts between repositories and keeps your repository updated with the latest fixes.

As the Pull Request must be made to the "develop" branch, this branch must always be updated between the fork and the "develop" branch of MONAN-Model.

Below are two methods to maintain this synchronization.

## 1. GitHub Web

**1.1. Go to your fork and click on "sync fork"**

![image](https://github.com/user-attachments/assets/9f4b40c0-fce3-45c3-9bbd-eafe9c8f9434)

**1.2. You will have two options: 'compare' or 'update branch'.**

![image](https://github.com/user-attachments/assets/15cc241d-3c32-47ce-ab76-ff1dc099f3b3)

**1.3. After update the "main" branch  switch to the "develop" branch and update it too.**

![image](https://github.com/user-attachments/assets/a0219810-22a5-4065-afe9-fc72f09749ed)

If changes from the upstream repository generate conflicts, GitHub will prompt you to create a pull request to resolve the conflicts.


## 2. Git command line

**2.1. Adding MONAN-Model as upstream**

In the terminal/folder of your fork.

`$ git remote add upstream https://github.com/monanadmin/MONAN-Model.git`

**2.2. Bring branches from the upstream remote repository**

`$ git fetch upstream`

**2.3. Merge from upstream**

`$ git checkout --track origin/develop`

`$ git merge upstream/develop`

Fork sync only updates the local copy of the repository. To update the fork on GitHub, you need to push the changes (`$ git push`).

If the local branch has unique commits, conflicts may need to be resolved.



## References

[1] Sincronizar uma bifurcação - https://docs.github.com/pt/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork?platform=linux

[2] Hacks do Github - Mantendo repositório forkado sincronizado com o original  - https://dev.to/jhonywalkeer/hacks-do-github-mantendo-repositorio-forkado-sincronizado-com-o-original-3p1p