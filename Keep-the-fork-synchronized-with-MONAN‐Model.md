It is very important to keep your fork synchronized with the MONAN-Model repository. Mainly before submitting a Pull Request. This avoids conflicts between repositories and keeps your repository updated with the latest fixes.

As the Pull Request must be made to the "develop" branch, this branch must always be updated between the fork and the "develop" branch of MONAN-Model.

Below are three methods to maintain this synchronization.

## 1. GitHub Web

**1.1. Go to your fork and click on "sync fork"**

![image](https://github.com/user-attachments/assets/9f4b40c0-fce3-45c3-9bbd-eafe9c8f9434)

**1.2. You will have two options: 'compare' or 'update branch'.**

![image](https://github.com/user-attachments/assets/15cc241d-3c32-47ce-ab76-ff1dc099f3b3)

**1.3. After update the "main" branch  switch to the "develop" branch and update it too.**

![image](https://github.com/user-attachments/assets/a0219810-22a5-4065-afe9-fc72f09749ed)

If changes from the upstream repository generate conflicts, GitHub will prompt you to create a pull request to resolve the conflicts. [1]


## 2. Git command line

**2.1. Adicionando o MONAN-Model como upstream**

git remote add upstream https://github.com/monanadmin/MONAN-Model.git

**2.2. Trazer as branches do repositório remoto upstream**

git fetch upstream

**2.3. Fazer o merge com base no upstream**

git checkout main

git merge upstream/main

A sincronização do fork só atualiza a cópia local do repositório. Para atualizar a bifurcação no GitHub.com, você precisa fazer push das alterações.

Se o branch local tiver commits exclusivos, poderá ser necessário resolver conflitos. 


## Referências

[1] Sincronizar uma bifurcação - https://docs.github.com/pt/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork?platform=linux

[2] Hacks do Github - Mantendo repositório forkado sincronizado com o original  - https://dev.to/jhonywalkeer/hacks-do-github-mantendo-repositorio-forkado-sincronizado-com-o-original-3p1p