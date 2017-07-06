# Bien utiliser git
## Git branch
Personne ne développera sur le projet principal. Lorsque vous voudrez développer une nouvelle fonctionnalité, il faudra créer une nouvelle branche et développer sur celle-ci. 

Voici quelques commandes utiles :

```javascript
// Créer une branch
$ git branch <BRANCHNAME>

// Changer de branch
$ git checkout <BRANCHNAME>

// Créer et se mettre sur cette branch 
$ git checkout -b graph
Switched to a new branch "<BRANCHNAME>"

// lister les branch
$ git branch
  prob53
* master // Vous êtes actuellement sur cette branch
  test

// Push une branch sur github
$ git push <REMOTENAME> <BRANCHNAME> 
```

Pour plus de précision sur git [Cliquez ici](https://education.github.com/git-cheat-sheet-education.pdf)

Vous pouvez voir à tout moment le contenu de votre branch sur github :

[[https://github.com/ClaireLozano/Hackathon_LR_2017/blob/master/Images_wiki/Branch_access.png | height = 400px]]

## Pull request
Lorsque vous pensez que le développement de votre fonctionnalité est terminé, faites une pull request afin de demander aux admins d'intégrer votre partie au projet principal.

1. Pour cela, rendez-vous sur la page du projet principal, cliquez sur l'onglet pull request puis sur le bouton "new pull request" : 

[[https://github.com/ClaireLozano/Hackathon_LR_2017/blob/master/Images_wiki/PullRequest1.png]]
 
2. Vous arriverez sur cette page. Sélectionner les deux projets à fusionner, la branch master puis votre branch personnel. Si les deux projets sont différents, il vous autorisera la pull request et vous pourrez cliquer sur create pull request :

[[https://github.com/ClaireLozano/Hackathon_LR_2017/blob/master/Images_wiki/PullRequest2.png]]

3. Il se peut que vous ayez créé un fork, dans ces cas-là, cliquez sur "compare cross fork" afin de pouvoir sélectionner votre propre projet et votre branch :
 
[[https://github.com/ClaireLozano/Hackathon_LR_2017/blob/master/Images_wiki/PullRequest3.png]]

## /!\ IMPORTANT /!\
Penser à régulièrement faire des pulls ! Plus vous serez à jour, moins vous aurez des problèmes lors de fusions de projets.