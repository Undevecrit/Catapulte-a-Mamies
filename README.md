# Catapulte à Mamies

Jeu mobile humoristique en paysage : chacun catapulte des mamies en fauteuil roulant pour casser la télé de la maison adverse.
**Version actuelle : V0.18.10**

## Règles de travail avec Hugo

- Répondre en français, simplement et brièvement (il lit sur téléphone).
- Pour un nouveau concept, proposer les idées avant de développer.
- Après toute modification, lister clairement les fichiers modifiés.
- Incrémenter le numéro de version affiché sur l’accueil.
- Il fournit parfois ses propres images (Canva) : les détourer proprement, y compris les vides intérieurs, et les intégrer en `data:` URI.
- Ne pas affirmer qu’une chose marche sans l’avoir vérifiée. Dire ce qui n’a pas été testé.

## Hébergement

- GitHub Pages, domaine `www.catapulteamamie.kdns.fr` (CNAME vers `undevecrit.github.io`).
- Fichiers à déployer : `index.html`, `manifest.webmanifest` et le dossier `icons/`. Ne pas supprimer le fichier `CNAME` du dépôt.
- `icons/` : logo rond (favoris, onglet, écran d’accueil du téléphone).
- `logos/` : `logo-titre.png` (vidéos de promo), `logo-rond.png`, `logo-assise.png` (pas encore utilisé).
- « Enforce HTTPS » doit être coché dès que GitHub le permet (le partage de lien en dépend).

## Technique

HTML, CSS et JavaScript sans build. Tout est dessiné dans des `<canvas>`.
Dépendances externes : PeerJS 1.5.4 (jsDelivr) et Google Fonts (Chewy, Nunito).
Les images fournies (pièce, gem, boutique, amis) sont intégrées en base64.

### Carte du code (chercher par nom)

| Sujet | Fonctions et constantes |
|---|---|
| État d’une manche | `S`, `reset()`, `endTurn()` |
| Physique et dégâts | `step()`, `fire()`, `boom()`, `drill()`, `hurt()`, `collapse()` |
| Niveaux et obstacles | `LV`, `obstacles()`, `scenery()`, `EVENTS` |
| Robot | `robot()` |
| Réseau | `start()`, `wire()`, `send()`, `begin()` |
| Mamies | `granny()`, `chair()`, `cat()`, `hat()` |
| Objets | `ARME` (en main), `JET` (à lancer) |
| Tenues | `SKINS`, `TH` (couleurs), `AMMO` (noms), `EX`, `PRIX`, `GEM`, `rarete()` |
| Interface | `ui()`, `hud()`, `icons()`, `home()`, `shop()`, `hero()` |

`EX` contient encore d’anciennes fonctions de dessin d’objets (indices 6 et 7) devenues inutiles : les objets viennent de `ARME` et `JET`. Son dernier élément (indice 8, la coiffe) sert toujours.

## Jeu

L’interface de partie regroupe le niveau, le chrono et l’état du tour dans le panneau latéral. Les objets sélectionnés et les cœurs des téléviseurs sont mis en évidence.

- Modes : contre le robot (4 forces), duo, trio. Code de partie à 4 lettres.
- 10 niveaux, chrono de 12 s (20 s en trio).
- La télé perd au maximum 1 cœur par tour : 3 cœurs (4 dès le niveau 5, 2 en trio).
- Munitions : sac, petit projectile (se divise en 3), turbo (perce 3 blocs), chat (enlève 2 blocs). Jamais deux fois la même de suite.
- En trio, la télé du centre a 3 cœurs au lieu de 2. Ses blocs de départ ont aussi 1 point de résistance supplémentaire.
- Dentier : gêne l’adversaire, 2 par manche.
- Ballons cadeaux : dentier, réparation ou double tir. 4 % de chances d’obtenir une Gem.
- Pièces, XP et rang (`1 + floor(sqrt(xp/100))`).
- 19 tenues, purement esthétiques. Trois s’achètent en Gems (Geek, Chanteuse, Diamant).

## Offre du Nouvel An

Tenue « 1er Janvier » : 500 pièces du 1er janvier 2027 à 00h00 (au lieu de 6 500), retirée de la vente le 4 janvier à 00h10 (heure du téléphone).
Ceux qui l’ont achetée la gardent. Constante `OFFRE`, fonctions `phase()`, `prixDe()`, `retiree()`.

## Saint-Sylvestre

Le 31 décembre et le 1er janvier (heure du téléphone) : compte à rebours, confettis, feux d’artifice et « Bonne année » à minuit.
Fonctions `fete()`, `annonce()` et le bloc final sur le canvas `#fx`. Purement décoratif : aucun effet sur la physique ni le réseau.

## Réseau : ce qu’il ne faut pas casser

- L’hôte est le joueur 0 et relaie les messages : `go`, `shot`, `teeth`, `skin`, `again`.
- Chaque téléphone **simule lui-même** les tirs. La physique doit rester déterministe.
- Tout hasard qui change le jeu passe par `rnd()` (graine : code + manche), jamais par `Math.random()`.
- Les obstacles mobiles dépendent de `S.t`, envoyé avec chaque tir (`T`).
- Tous les joueurs doivent avoir la même version.

## Sauvegarde (`localStorage`)

`mamies-pieces`, `mamies-profil` (XP, gems, niveaux débloqués), `mamies-boutique` (`owned`, `worn`, `v:2`).
Si les indices des tenues changent, **migrer les achats** et augmenter `v`.

## Style

```
--bg-main #FDF6EC   --bg-panel #F3E3CC   --wood-dark #5C3A28
--accent-primary #D95D39   --accent-secondary #E8A838
--state-ok #6B8E4E   --state-alert #B8332A
--ink-main #2D1B12   --ink-on-accent #FFFDF9
```

- Dessins à plat, contours sombres épais (le fauteuil est la référence, il plaît à Enzo).
- Accueil : papier peint chaud fixe. Enzo n’a pas aimé le fond animé « montée dans le ciel » ni les voiles grisâtres.
- Le fichier contient des règles CSS successives qui s’écrasent : **la dernière gagne**.

## Tester avant de livrer

1. Extraire le `<script>` et lancer `node --check`.
2. Ouvrir le jeu avec Playwright (844×340 et 390×700), relever les erreurs et **regarder les captures**.
3. Contre le robot, on peut lancer une partie sans réseau ; vérifier aussi le trio avec `N=3; begin()`.

## Pièges déjà rencontrés

- Le canvas du jeu doit être sélectionné par `#stage canvas`, pas `canvas`.
- Un remplacement global de couleur a déjà abîmé les robes.
- Modifier `endTurn()` a déjà rattaché un `else` au mauvais `if` (les ballons disparaissaient).
- Des dégâts `undefined` détruisaient la télé en un coup.

## Limites connues

- Non vérifié par l’IA sur un vrai iPhone ni en vraie partie réseau.
- PeerJS peut échouer sur certains réseaux (alternative envisagée : Firebase, offre gratuite).
- Les sauvegardes sont locales à chaque appareil et modifiables par le joueur.
- Les PNG de mamie exportés pour Canva datent de l’ancien dessin.

## MéméPass

- 100 paliers, 100 XP par palier. L’XP gagnée en partie alimente le rang général et le pass à partir de cette version.
- Saison mensuelle, du 1er au 30, ou du 1er au 28 février. Le 31 et le 29 février des années bissextiles sont réservés à la récupération. La nouvelle saison commence le 1er du mois suivant, à minuit, selon l’heure locale.
- Les récompenses sont récupérées manuellement. Les pièces et les tenues déjà récupérées sont conservées. Les paliers non récupérés expirent au changement de mois.
- Trois thèmes et tenues de saison alternent. Une tenue déjà possédée est remplacée par 750 pièces.
- La route MéméPass+ et la boîte Légendaire du palier 100 sont indisponibles. Aucun paiement n’est intégré. La liste prévue pour la boîte est consultable dans le menu.
- Les données du pass sont enregistrées localement sous `mamies-pass`. Comme le reste de la sauvegarde, elles dépendent de l’appareil et de son horloge.

## Shop payant

- MéméPass+ à 2,99 €. Cadre Prestige et Sillage étoilé à 0,49 € chacun, Pack Prestige à 0,79 €.
- Le sillage est une traînée d’étoiles purement décorative.
- Packs prévus de pièces et de Gems, avec quantités et prix affichés dans le Shop.
- Caisses communes, rares, épiques, légendaires et mythiques à contenu fixe affiché avant achat.
- Une caisse surprise gratuite est gagnée toutes les 1 000 XP de partie. Son contenu possible et ses chances sont affichés. Elle ne s’achète pas.
- Les boutons d’achat restent désactivés. Aucun paiement n’est collecté. La validation sécurisée des achats devra être intégrée avant toute vente.
- Les droits, les équipements et les caisses gratuites sont enregistrés localement. Les effets Prestige sont visuels.
- Au palier 100, les boîtes Légendaire et Mythique du pass restent indisponibles.

## Pictogrammes du MéméPass

- Deux pictogrammes vectoriels originaux sont intégrés au menu, aux routes et au Shop. Les fichiers SVG sont aussi fournis séparément.
- Le ticket avec étoile représente le pass gratuit. Le ticket violet avec gemme représente le MéméPass+.
