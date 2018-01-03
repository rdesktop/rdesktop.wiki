Voici les étapes pour travailler avec GitHub et contribuer au projet rdesktop ceci s'adresse a des développeurs. Attention vous ne devrez jamais faire de commit sur la branche master de votre fork, en effet la mise à jour sera simplement à travers la branche maîtresse du projet rdesktop. Votre fork est utilisé pour créer des branches de travail et pour les demandes de pull.

- Créer un compte GitHub

- Forker le projet rdesktop

- Cloner votre fork rdesktop dans votre espace de travail local

        git clone https://github.com/<github-username>/rdesktop.git
 
- Mise en place sur votre référentiel cloné du lien avec la branche maitresse de rdesktop 

        git remote add upstream https://github.com/rdesktop/rdesktop.git
        git fetch upstream


Maintenant, que vous avez configuré un clone operationnel, vous pouvez commencer à contribuer à rdesktop. Pour résoudre un problème (bug) de rdesktop, il vous faudra créer une branche de travail (working branch). Valider (commit) vos changements sur cette branche et ensuite, poussez-les (push) sur votre fork de rdesktop sur le site GitHub.  Lorsque vos changements sont poussés (pushed), vous pourrez alors créer une demande d'integration (create a pull-request) de votre branche dans le projet maitre rdesktop.

- Premièrement, mettre à jour de votre branche principale des forks avec le projet rdesktop maitre

        git fetch upstream
        git merge upstream/master
        git push origin master

- Créez une branche de travail qui sera utilisée pour la future demande d'integration (pull-request). Cette branche ne doit contenir que modification (commit) concernant le problème à résoudre.

        git checkout -b probleme1234

- Valider vos changements (commit) seulement ceux liés au probleme1234

- Poussez (push) votre branche de travail avec vos changements validés sur votre fork 

        git push --set-upstream origin probleme1234

- Maintenant, visitez votre  fork rdesktop sur GitHub, et cliquez sur la branche publiée et faite une demande d'integration (pull-request) pour cette branche de travail avec vos corrections.