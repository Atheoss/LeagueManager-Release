# LoL Manager

## [Télécharger LoL Manager 0.1.12](https://github.com/Atheoss/LeagueManager-Release/releases/download/v0.1.12/LoL-Manager-Setup-0.1.12.exe)

version 0.1.12 · publiée le 10 décembre 2026 · Windows · 117 Mo

Un clic sur le lien télécharge directement `LoL-Manager-Setup-0.1.12.exe`. Les anciennes versions sont sur la page [Releases](https://github.com/Atheoss/LeagueManager-Release/releases).

## Installer

1. Télécharge l'installateur avec le lien tout en haut.
2. Lance-le. Il s'installe pour ton compte Windows seulement, sans droits administrateur.
3. L'installateur n'est pas signé : si Windows SmartScreen affiche « Windows a protégé votre ordinateur », clique sur « Informations complémentaires » puis « Exécuter quand même ».

## Ajouter ta clé API Riot

Sans clé, l'app marche déjà avec le client LoL : un compte se met à jour quand tu te connectes dessus. Avec une clé API Riot (gratuite), elle rafraîchit tous tes comptes, remplit ton historique et l'onglet Progresser, montre le rang, le niveau et la maîtrise des joueurs de ta partie, et propose les builds conseillés.

### 1. Récupérer la clé

1. Va sur [developer.riotgames.com](https://developer.riotgames.com) et clique sur **LOGIN** en haut à droite. Connecte-toi avec ton compte Riot, le même que pour jouer.

   ![Le portail développeur de Riot, bouton LOGIN en haut à droite](images/cle-api-1-portail.png)

2. Une fois connecté, la page d'accueil du portail affiche ta clé de développement, dans **DEVELOPMENT API KEY**. Elle commence par `RGAPI-`. Si elle est marquée **Expired**, coche « Je ne suis pas un robot » et clique sur **REGENERATE API KEY** pour en avoir une nouvelle. Clique ensuite sur **Copy** pour la copier.

   ![Le bloc DEVELOPMENT API KEY du portail, avec Copy et REGENERATE API KEY (clé masquée ici)](images/cle-api-2-cle.png)

### 2. La coller dans LoL Manager

3. Ouvre LoL Manager, onglet **Réglages**, carte **Clé API Riot**.

   ![La carte Clé API Riot dans les Réglages](images/cle-api-3-reglages.png)

4. Colle la clé dans le champ, puis clique sur **Vérifier et enregistrer**.

   ![La clé collée dans le champ](images/cle-api-4-collee.png)

5. « Clé vérifiée et enregistrée. » : c'est bon. La clé est chiffrée sur ton PC et n'est envoyée qu'à Riot.

   ![La clé enregistrée](images/cle-api-5-ok.png)

### Chaque jour : renouveler la clé

La clé de développement se désactive au bout de 24 heures. L'app affiche alors « Clé API Riot invalide ou expirée. » : retourne sur le portail, coche « Je ne suis pas un robot », clique sur **REGENERATE API KEY** puis sur **Copy**, et colle la nouvelle clé dans la même carte de LoL Manager, avec **Vérifier et enregistrer**.

Pour ne plus le faire chaque jour, tu peux demander une clé personnelle, qui ne se désactive pas : sur le portail, clique sur **REGISTER PRODUCT**, choisis le projet personnel et décris ton utilisation dans le formulaire. Riot examine la demande avant de donner la clé.

## Mettre à jour

L'app regarde ce dépôt au démarrage puis toutes les 6 heures. Quand une nouvelle version est publiée, un bouton « Mettre à jour » apparaît en haut à droite : elle se télécharge, s'installe et se relance toute seule. Tes réglages et tes données sont gardés.
