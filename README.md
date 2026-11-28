# Face B : jeux musicaux sur Spotify

Une web app (PWA) sans serveur : quelques fichiers statiques à héberger n’importe où en https.

## Les jeux

- **Blind test** : sons du catalogue Spotify (genres + décennies + difficulté), de tes playlists, de tes titres likés ou de ton top. Trois modes : réponse libre avec buzzers, QCM 4 choix, Intro express (1 s, 2 s, 4 s, 8 s, 16 s).
- **Devine l’année** : le plus proche marque 1 point, l’année pile en rapporte 3.
- **Popularité** : deviner le nombre de fans d’un artiste ou d’auditeurs d’un titre, ou jouer à « plus ou moins ».
- **Quelle playlist ?** : un son tiré de 2 à 6 de tes playlists, chacun devine d’où il vient.
- **Chrono** (façon Hitster) : chacun place les sons dans sa frise chronologique, le premier à N cartes gagne.

Plusieurs joueurs (1 à 6) sur un seul téléphone. Les scores s’additionnent sur la soirée.

## Mise en route (10 minutes)

### 1. Héberger les fichiers

**Option A : GitHub Pages (gratuit, marche depuis un téléphone)**
1. Sur github.com : New repository, nom `faceb`, Public.
2. « uploading an existing file » : dépose tous les fichiers (pas le dossier), puis Commit.
3. Settings, Pages, Branch `main` / `(root)`, Save. Une minute plus tard l’app est sur `https://TONPSEUDO.github.io/faceb/`.

**Option B : sur un ordinateur, sans rien héberger**
Dans le dossier : `python3 -m http.server 8888`, puis ouvre **http://127.0.0.1:8888/** (pas `localhost`, Spotify le refuse).
Avantage : sur ordinateur, le son peut sortir du navigateur lui-même et le titre reste caché.

### 2. Régler ton app Spotify

1. https://developer.spotify.com/dashboard, ouvre ton app (ou crée-la en cochant Web API et Web Playback SDK).
2. Settings, Edit, Redirect URIs : ajoute l’adresse exacte que l’app t’affiche dans Réglages (avec le `/` final), par exemple `https://TONPSEUDO.github.io/faceb/`. Save.
3. Copie le **Client ID**.

### 3. Lancer

Ouvre l’app, Réglages, colle le Client ID, « Enregistrer et connecter ». C’est tout.

## Le son

Dans l’écran de chaque jeu, « Où joue le son ? » :
- **Ce navigateur** (ordinateur seulement) : Spotify joue directement dans la page.
- **Un appareil Spotify** (ton téléphone, une enceinte, un ordi) : ouvre l’appli Spotify dessus, lance n’importe quel son, puis « Actualiser les appareils ». L’appli affiche le titre : ne la regardez pas.
- **Extraits 30 s** : aperçus Deezer / iTunes joués dans la page, sans appli Spotify.

## Ce que Spotify ne permet plus (février 2026)

- Les apps en mode développement exigent un compte **Premium** pour leur propriétaire, et 5 comptes maximum (à ajouter dans User Management). Un seul compte connecté suffit pour jouer à plusieurs.
- Les **auditeurs mensuels** et la popularité ne sont plus fournis. Le jeu Popularité utilise les abonnés Spotify si ton app y a encore accès, sinon les **fans Deezer** ; pour les titres, les **auditeurs Last.fm** (clé API gratuite à coller dans Réglages).
- Seules **tes propres playlists** (et les collaboratives) sont lisibles : les playlists suivies n’apparaissent pas.
- La recherche par genre dépend des genres que Spotify attribue aux artistes ; si un genre ne donne rien, l’app le signale et joue toutes les musiques des décennies choisies.

## Astuces

- iPhone : joue directement dans Safari. Si tu l’ajoutes à l’écran d’accueil, reconnecte-toi une fois depuis l’app installée.
- Clavier sur ordinateur : touches 1 à 6 pour buzzer.
- `?demo` à la fin de l’adresse : mode démo sans Spotify (sans son) pour découvrir l’interface.
