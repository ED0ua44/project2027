# PROJECT 2027 – THE NEW YEAR MISSION

Application web pour préparer ensemble la soirée du Nouvel An 2027 : missions à cocher, points et badges, classement, budget avec remboursements, planning de la soirée et compte à rebours.

**Lien de l’application :** https://ED0ua44.github.io/project2027/

Date visée par le compte à rebours : 1er janvier 2027, 00:00, heure de Luxembourg (UTC+1), quel que soit le fuseau de l’appareil.

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | Toute l’application (un seul fichier, sans installation) |
| `README.md` | Ce document |

Les données ne sont **pas** dans ce dépôt. Elles sont enregistrées dans un second dépôt **privé**, `project2027-data`, dans le fichier `data.json`.

## Fonctionnement des données

- Chaque appareil garde une copie locale (stockage du navigateur).
- Avec le code d’accès (token), l’application lit et écrit `data.json` dans `ED0ua44/project2027-data` via l’API GitHub.
- Les changements sont envoyés environ 1,5 seconde après chaque action. Les autres appareils se mettent à jour toutes les 30 secondes, ce n’est donc pas instantané.
- Si deux personnes modifient en même temps, la version la plus récente de chaque élément est conservée. Les suppressions sont aussi synchronisées.
- Sans token, l’application reste en lecture seule : elle n’écrit jamais.

## Mise en place (une seule fois, par l’organisateur)

1. **Site** : dépôt `project2027`, public, avec `index.html` à la racine. Dans *Settings → Pages*, choisir *Deploy from a branch*, branche `main`, dossier `/ (root)`.
2. **Données** : créer le dépôt `project2027-data`, **privé**, avec un README (pour créer la branche `main`).
3. **Token** : *Profil → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token*.
   - Expiration : après le 2 janvier 2027.
   - Repository access : *Only select repositories* → `project2027-data` uniquement.
   - Permissions → Repository permissions → **Contents : Read and write**.
   - Copier le token immédiatement (GitHub ne le réaffiche plus).
4. Ouvrir le lien de l’application, aller dans **More**, coller le token, cliquer sur **Enregistrer**.
5. Le badge doit afficher **Synchronisé avec GitHub** et `data.json` apparaît dans `project2027-data`.

## Pour les amis

1. Ouvrir le lien de l’application.
2. Aller dans **More**, coller le token reçu en message privé, puis **Enregistrer**.
3. C’est fait : le token reste sur leur téléphone, il ne faut le coller qu’une fois.

## Durée de conservation

- Une fois synchronisé, un prénom ajouté est stocké dans `data.json` : il reste tant que personne ne le retire (bien au-delà de 11 jours) et chaque version reste dans l’historique GitHub.
- Un prénom ajouté **sans token** n’existe que sur ce téléphone. Il est envoyé dès que le token est collé dans More.
- Certains navigateurs (surtout Safari sur iPhone) effacent les données d’un site non ouvert pendant environ 7 jours. Les données partagées sont alors rechargées depuis GitHub, mais il faut recoller le token.
- Le token doit expirer **après le 2 janvier 2027** pour couvrir toute la période.

## Sécurité

- Ne jamais écrire le token dans ce dépôt, dans un groupe public ou dans une capture d’écran.
- Le token ne donne accès qu’à `project2027-data`, jamais au site.
- Si le token fuite : le révoquer dans GitHub, en créer un nouveau et le renvoyer aux amis.
- Le dépôt des données étant privé, une personne sans token ne voit rien.

## Dépannage

| Message ou symptôme | Cause probable |
|---|---|
| « Lecture seule : ajoute le code d’accès » | Le token n’est pas enregistré, le recoller dans More |
| Erreur 401 ou 403 | Token mal copié, expiré, ou permission *Contents* manquante |
| Erreur 404 | Le dépôt `project2027-data` n’existe pas ou son nom est différent |
| Les changements n’arrivent pas | Attendre 30 secondes ou rouvrir l’application |
| « Local uniquement » | Le pseudo GitHub n’est pas renseigné dans `index.html` (constante `GH`) |

## Fonctionnalités

- Intro animée, boule disco 3D interactive, compte à rebours, jauge de progression et messages dynamiques.
- Missions : cartes et Kanban (glisser-déposer), recherche, filtres, tri, priorité, difficulté, commentaires.
- Points, badges et classement calculés à partir des missions réellement terminées.
- Liste des participants (prénoms modifiables, avatar au choix).
- Budget par catégorie, dépenses, calcul « qui rembourse qui » (parts égales, arrondi au centime). Un remboursement n’est compté qu’après confirmation.
- Planning de la soirée, fil d’activité, Party Mode.
- Option pour désactiver les animations ; le paramètre système « réduire les animations » est respecté.

## État des tests

- La logique de synchronisation (création de `data.json`, fusion de modifications simultanées, suppressions, lecture seule sans token) a été testée contre une simulation de l’API GitHub.
- Le calcul des remboursements a été vérifié par un test (les soldes s’annulent).
- À faire par l’organisateur avant la soirée : un test réel à deux téléphones avec le vrai token.

## Limites connues

- Les dépenses se partagent seulement à parts égales entre les personnes concernées.
- Pas de Party Readiness Score, de Random Mission ni de Daily Challenge.
- Les missions viennent de l’onglet ORGANISATION du Google Sheets d’origine. Aucune date limite ni difficulté n’y figurait : une mission sans difficulté compte comme « normale ».
