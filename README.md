## Pourquoi l’application n’a-t-elle pas besoin de stocker directement les mots de passe ?

### Parce que Firebase joue le rôle de fournisseur d'identité : c'est lui qui reçoit, hache et stocke les mots de passe de façon sécurisée. L'application ne manipule jamais le mot de passe en clair — elle reçoit uniquement un token JWT confirmant que l'utilisateur est authentifié. En cas de fuite de la base de données de l'application, aucun mot de passe n'est compromis.

## L’utilisateur existe-t-il dans l’application ou chez le fournisseur ?

### Chez le fournisseur (Firebase). L'application ne possède aucune base d'utilisateurs propre — elle interroge Firebase qui lui répond avec un token ou une erreur. L'application ne "connaît" l'utilisateur que via ce token.

## Que contrôle encore l’application cliente ?

### L'application contrôle uniquement l'interface et la logique d'affichage : quelles zones montrer ou cacher, quels messages d'erreur présenter à l'utilisateur, et ce qui se passe après la connexion (redirection, chargement de données, etc.). La vérification des identifiants est entièrement déléguée à Firebase.



## En quoi la création de compte depuis l’application change-t-elle le rôle de l’application ?

### Avant, l'application était passive : elle vérifiait juste des identifiants existants. Avec la création de compte, elle devient active : elle peut elle-même demander à Firebase de créer de nouveaux utilisateurs. Elle devient un point d'entrée dans le système d'identité, ce qui implique plus de responsabilités (validation des données, gestion des erreurs, sécurité des formulaires).


## Pourquoi faut-il valider les champs côté client même si Firebase vérifie déjà certaines contraintes ?

### Pour deux raisons principales :

- Expérience utilisateur : afficher immédiatement un message d'erreur sans attendre la réponse réseau de Firebase (ex: champ vide, email mal formaté, mots de passe qui ne correspondent pas).
- Économie de ressources : éviter des appels réseau inutiles vers Firebase pour des erreurs détectables localement. La validation côté client ne remplace pas celle de Firebase — elle la complète.

## Une politique plus stricte améliore-t-elle toujours la sécurité réelle ?

### Pas nécessairement. Une politique trop stricte (ex: 16 caractères, majuscules, symboles obligatoires) pousse les utilisateurs à noter leurs mots de passe ou à utiliser des schémas prévisibles (ex: Password1!). La sécurité réelle dépend aussi du comportement de l'utilisateur — un mot de passe long mais aléatoire et stocké dans un gestionnaire est plus sûr qu'un mot de passe "complexe" mais mémorisé de façon fragile.


## Quel est le risque d’un mot de passe “conforme” mais réutilisé ailleurs ?

### C'est le risque de credential stuffing : si ce mot de passe fuite depuis un autre service (ex: une base de données piratée), des attaquants peuvent l'utiliser automatiquement pour tenter de se connecter à tous les autres services. Un mot de passe conforme mais réutilisé donne une fausse impression de sécurité — la solidité du mot de passe ne compte plus si l'attaquant le connaît déjà.



## Quelle différence entre un compte local Firebase email/mot de passe et une authentification fédérée ?

### Avec un compte local, c'est Firebase qui stocke et vérifie le mot de passe — il est responsable de la sécurité du stockage. Avec une authentification fédérée (ex: Google), Firebase ne gère plus le mot de passe du tout : il délègue la vérification au fournisseur externe (Google), et reçoit en retour un token confirmant l'identité. L'utilisateur s'authentifie sur l'interface de Google, pas sur celle de l'application.


## L’application connaît-elle le mot de passe Google de l’utilisateur ?

### Non, jamais. L'application ne voit que le token retourné par Google après authentification. Le mot de passe Google est saisi sur les serveurs de Google — il ne transite pas par l'application ni par Firebase. C'est précisément l'intérêt de la fédération d'identité.



