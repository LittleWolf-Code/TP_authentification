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

# TD Réflexion sur un passage de Authentication à ProSantéConnect

## 1. Dans l’application Firebase actuelle, quelles fonctionnalités dépendent d’un “compte local géré par le fournisseur” ?

Dans l'application Firebase actuelle, tout repose sur des comptes locaux Firebase :

- La connexion email/mot de passe (signInWithEmailAndPassword)
- La création de compte (createUserWithEmailAndPassword)
- La réinitialisation de mot de passe (sendPasswordResetEmail)
- La gestion de session (onAuthStateChanged, signOut)

Toutes ces fonctionnalités supposent que Firebase stocke et gère les identifiants. Avec PSC, Firebase ne gère plus rien — c'est PSC qui détient les identités des professionnels de santé.

## 2. Si on remplace Firebase par Pro Santé Connect, quels écrans deviennent inadaptés ou doivent être repensés ?

- La page de connexion (login.html) : le formulaire email/mot de passe n'a plus lieu d'être — PSC impose une redirection vers son propre portail d'authentification.
- La page d'inscription (register.html) : complètement supprimée — on ne crée pas de compte PSC depuis l'application, les professionnels de santé ont déjà une identité PSC.
- La page "mot de passe oublié" (forgot-password.html) : supprimée — la gestion du mot de passe appartient entièrement à PSC, l'application n'y a pas accès.
- Le dashboard : doit être adapté pour lire les informations issues du token PSC (RPPS, profession, spécialité) plutôt qu'un simple email.

## 3. Qu’est-ce que l’application devrait faire à la place d’un formulaire de connexion local ?

L'application doit simplement afficher un bouton "Se connecter avec Pro Santé Connect" qui déclenche une redirection vers l'authorization endpoint de PSC. Le flux est :

- L'utilisateur clique → redirigé vers le portail PSC
- Il s'authentifie sur le portail PSC (carte CPS, MSSanté, etc.)
- PSC redirige vers l'URL de callback de l'application avec un code d'autorisation
- L'application échange ce code contre des tokens au token endpoint

L'application ne collecte jamais les identifiants — elle délègue entièrement à PSC.

## 4. Quelles nouvelles informations techniques faudrait-il configurer côté application ?

Il faudrait configurer :

- Un client_id et un client_secret obtenus lors de l'enregistrement du client auprès de PSC
- Une URL de redirection (redirect_uri) enregistrée chez PSC, vers laquelle PSC renvoie l'utilisateur après authentification
- L'authorization endpoint et le token endpoint de PSC pour construire les requêtes OIDC
- Les scopes demandés (ex: openid, profile, données professionnelles)
- La logique de validation du token JWT retourné par PSC (vérification de la signature, de l'expiration, de l'issuer)

## 5. Qu’est-ce qui change dans la responsabilité de l’application ?

Avec Firebase, l'application était active : elle appelait directement le SDK pour créer des comptes, vérifier des mots de passe, envoyer des emails.
Avec PSC, l'application devient passive et délégataire : elle ne fait que rediriger l'utilisateur, récupérer un token, et faire confiance à PSC pour l'identité. Elle n'a plus aucune responsabilité sur la gestion des mots de passe ou des comptes — en contrepartie, elle doit implémenter correctement le flux OIDC et sécuriser la gestion des tokens.

## 6. Que peut-on conserver malgré tout de l’application Firebase actuelle ?

- La logique d'affichage conditionnelle selon l'état de connexion (montrer/cacher des sections)
- La protection des pages (vérifier qu'un token valide existe avant d'afficher le dashboard)
- Les fonctions utilitaires comme setMessage, isValidEmail
- La gestion de session côté client (stocker et lire le token, détecter l'expiration)
- La page dashboard dans sa structure, en adaptant les données affichées pour utiliser les infos du token PSC plutôt que l'email Firebase
- 
## 7. Pourquoi le passage à PSC est-il plus lourd qu’un simple changement de SDK ?

Parce que ce n'est pas juste remplacer des fonctions — c'est changer de paradigme d'authentification :

- Avec Firebase, tout est géré par un SDK simple avec des appels directs (signIn, signOut). Avec PSC, il faut implémenter manuellement un flux OAuth 2.0 / OIDC complet (redirection, échange de code, validation de token).
- Il faut enregistrer l'application auprès de PSC et obtenir un accès à l'environnement d'intégration avant même de pouvoir développer.
- Les contraintes de sécurité sont plus élevées : TLS 1.2 obligatoire, validation rigoureuse des JWT, gestion sécurisée du client_secret.
- Le périmètre métier change : PSC est spécifique aux professionnels de santé — les données du token (RPPS, profession, spécialité) nécessitent une adaptation de toute la logique applicative qui utilisait jusqu'ici un simple email.



