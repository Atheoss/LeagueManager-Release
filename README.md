# LoL Manager

## [Télécharger LoL Manager 1.0.5](https://github.com/Atheoss/LeagueManager-Release/releases/download/v1.0.5/LoL-Manager-Setup-1.0.5.exe)

version 1.0.5 · publiée le 17 décembre 2026 · Windows · 117 Mo

Un clic sur le lien télécharge directement `LoL-Manager-Setup-1.0.5.exe`. Les anciennes versions sont sur la page [Releases](https://github.com/Atheoss/LeagueManager-Release/releases).

**Première fois ?** Une fois l'app installée, ajoute ta clé API Riot (gratuite) pour tout débloquer : **[le tuto pas à pas de la clé API](#ajouter-ta-clé-api-riot)**.

## Aperçu

*Captures faites avec des comptes et des parties de test.*

**En champ select** : ta lane, le matchup face à ton adversaire probable et les alliés qui comptent le plus pour toi, d'après les parties Maître+ et ton historique.

![La champ select : ta lane, le matchup et tes alliés](images/app-1-champ-select.png)

**Dès le loading screen** : les 10 joueurs de la partie avec leur rang, leur niveau, leur maîtrise du champion et ton bilan avec ou contre eux.

![Les 10 joueurs de la partie](images/app-2-partie.png)

**Par-dessus le jeu**, un overlay discret : tes CS par minute face à ta moyenne. Juste dessous, le temps avant le prochain drake et avant l'objectif du haut du moment : les larves, puis le Herald, puis Nashor.

![L'overlay et les timers des objectifs, ici sur un fond d'exemple](images/app-3-overlay.png)

**Quand tu tiens Tab**, le gold s'ajoute sur le tableau des scores du jeu : le total des deux équipes en haut, et au milieu l'écart de chaque duel, en bleu si ton équipe est devant, en rouge si c'est celle d'en face.

![Le gold sur le tableau des scores, ici sur un tableau d'exemple](images/app-8-gold-tab.png)

**Ou sur ton deuxième écran**, une fenêtre en direct : score, objectifs, tes stats face à ta moyenne et le tableau des scores.

![La fenêtre en direct](images/app-4-en-direct.png)

**Progresser** : la revue de ta dernière partie face aux joueurs Maître+ et à tes habitudes, et tes résultats selon le moment.

![L'onglet Progresser](images/app-5-progresser.png)

**Historique et comptes** : tes parties avec un coach, et tous tes comptes (main ou smurf) avec leur rang.

![L'historique](images/app-6-historique.png)

![Les comptes](images/app-7-comptes.png)

## Installer

1. Télécharge l'installateur avec le lien tout en haut.
2. Lance-le. Il s'installe pour ton compte Windows seulement, sans droits administrateur.
3. L'installateur n'est pas signé : si Windows SmartScreen affiche « Windows a protégé votre ordinateur », clique sur « Informations complémentaires » puis « Exécuter quand même ».
4. Ajoute ta clé API Riot dans l'app : [suis le tuto juste en dessous](#ajouter-ta-clé-api-riot).

## Ajouter ta clé API Riot

Sans clé, l'app marche déjà avec le client LoL : un compte se met à jour quand tu te connectes dessus. Avec une clé API Riot (gratuite), elle rafraîchit tous tes comptes, remplit ton historique et l'onglet Progresser, montre le rang, le niveau et la maîtrise des joueurs de ta partie, et propose les builds conseillés.

Demande une **clé personnelle** : tu la demandes une seule fois et elle ne se désactive pas. La clé de développement affichée sur la page d'accueil du portail, elle, se désactive toutes les 24 heures.

> [!WARNING]
> **Ne partage jamais ta clé API.** Elle est associée à ton compte Riot, et Riot ne veut pas qu'elle soit donnée à des personnes extérieures à ton projet : une clé partagée ou mal protégée peut être révoquée, et ton accès à l'API suspendu. Colle-la seulement dans LoL Manager, sur ton PC (elle y est chiffrée et n'est envoyée qu'à Riot), jamais dans un message, une capture d'écran ou un fichier partagé. Si elle a fuité, crée-en une nouvelle avec **NEW API KEY** (étape 6) et remplace-la dans LoL Manager.

### 1. Demander ta clé personnelle (une seule fois)

1. Va sur [developer.riotgames.com](https://developer.riotgames.com) et clique sur **LOGIN** en haut à droite. Connecte-toi avec ton compte Riot, le même que pour jouer.

   ![Le portail développeur de Riot, bouton LOGIN en haut à droite](images/cle-api-1-portail.png)

2. Sur la page d'accueil du portail, clique sur **REGISTER PRODUCT**.

   ![Le bouton REGISTER PRODUCT sur la page d'accueil du portail](images/cle-api-2-register.png)

3. Dans le cadre **PERSONAL API KEY** (à droite), clique sur **REGISTER PRODUCT**, puis accepte les règles de Riot avec **I Agree**.

   ![Les deux types de clé : PRODUCTION API KEY et PERSONAL API KEY](images/cle-api-3-type.png)

4. Remplis le formulaire **NEW PRODUCT APPLICATION** :
   - **Product Name** : un nom à toi, par exemple `LoL Manager perso`.
   - **Product Description** : Riot refuse les descriptions trop vagues. Tu peux reprendre celle-ci, qui dit ce que fait LoL Manager avec ta clé :

     ```text
     Personal desktop app (LoL Manager) used only by me on my own PC. It shows the rank, level and recent games of my own accounts (Account-V1, Summoner-V4, League-V4, Match-V5), the players of my current game with their rank and champion mastery (Spectator-V5, League-V4, Champion-Mastery-V4), and computes champion build statistics from Master+ ranked solo games (League-V4 apex leagues, Match-V5 matches and timelines). Data is stored locally on my PC and never shared or published. Requests are rate-limited to stay under 80% of the key limits.
     ```

   - **Product Group** : laisse **Default Group**.
   - **Product URL** : laisse vide.
   - **Product Game Focus** : **League of Legends**.

   Valide la case « Je ne suis pas un robot » si elle s'affiche, puis clique sur **Submit**.

   ![Le formulaire NEW PRODUCT APPLICATION](images/cle-api-4-formulaire.png)

5. Riot examine ta demande avant de l'accepter, ce qui peut prendre un peu de temps. Ton produit apparaît dans le menu de gauche du portail, sous **DEVELOPMENT API KEY** ; son **Status** passe à **Approved** quand il est accepté.

### 2. Copier ta clé

6. Une fois ta demande acceptée, clique sur le nom de ton produit dans le menu de gauche du portail. Ta clé est dans **GENERAL INFO**, sur la ligne **API Key** : sélectionne-la et copie-la (Ctrl+C). **NEW API KEY** sert seulement à remplacer une clé qui a fuité.

   ![La page du produit : Status Approved et API Key (masquée ici)](images/cle-api-5-cle.png)

### 3. La coller dans LoL Manager

7. Ouvre LoL Manager, onglet **Réglages**, carte **Clé API Riot**.

   ![La carte Clé API Riot dans les Réglages](images/cle-api-6-reglages.png)

8. Colle la clé dans le champ, puis clique sur **Vérifier et enregistrer**.

   ![La clé collée dans le champ](images/cle-api-7-collee.png)

9. « Clé vérifiée et enregistrée. » : c'est bon, tu n'as plus rien à refaire.

   ![La clé enregistrée](images/cle-api-8-ok.png)

> [!NOTE]
> Une clé toute neuve peut mettre quelques minutes à fonctionner. Si LoL Manager affiche « Clé API Riot invalide ou expirée. » juste après que tu l'as créée, attends quelques minutes et clique à nouveau sur **Vérifier et enregistrer**.

### En attendant que ta clé personnelle soit acceptée

Tu peux utiliser la clé de développement : sur la page d'accueil du portail, dans **DEVELOPMENT API KEY**, clique sur **Copy** et colle-la dans LoL Manager de la même façon. Elle se désactive au bout de 24 heures : il faut alors cliquer sur **REGENERATE API KEY** (après la case « Je ne suis pas un robot ») et recoller la nouvelle, jusqu'à ce que ta clé personnelle arrive. Les mêmes règles s'appliquent : ne la partage pas.

## Mettre à jour

L'app regarde ce dépôt au démarrage puis toutes les 6 heures. Quand une nouvelle version est publiée, un bouton « Mettre à jour » apparaît en haut à droite : elle se télécharge, s'installe et se relance toute seule. Tes réglages et tes données sont gardés.
