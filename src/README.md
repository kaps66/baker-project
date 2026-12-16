# Flappy Baguette — Boulangerie Infinie (8-bit)

Jeu flappy-bird en français, plein écran, 100 % 8-bit dessiné en code (aucune image, aucun son externe).

## Fichiers
- `main.pjs` : titre + `quizData()` (65 questions CAP Boulanger).
- `index.html` : tout le jeu (canvas 100vw x 100dvh, HUD, menus, 14 skins, sons WebAudio).

## Gameplay
- Joueur = pain 8-bit équipé, **sans aile** : squash & stretch + inclinaison douce.
  Collision = cercle `bird.r` x0.8.
- **3 vies** : four, cloison, sol ou mauvaise réponse = -1 vie (rebond + 1,5 s
  d'invincibilité clignotante). Le pain **noircit** à chaque touche (mouchetis + craquelures braise + halo + traînée fumée/braises).
  À 0 vie : chute **enflammée** (traînée flammes/braises/fumée), puis **destruction physique live, sans explosion** : le sprite (36x26 px, couleurs pré-hit) tombe en corps rigide puis ÉCLATE au contact en morceaux (cellules 6x6) avec vitesse, rotation et rebonds sur la dune ; atterrissage doux (petit nuage aux couleurs du pain, marque légère, pouf feutré — ni flash, ni ondes, ni gerbe) ; chaque morceau posé fond en poussière qui nourrit la dune puis disparaît ; la dune adopte la couleur moyenne du pain (bords adoucis + ombre de contact) ; sol texturé (grain/cailloux par biome) ; fin en français (PARTIE TERMINÉE + cause seule).
- Tuyaux = fours en briques 8-bit (1 pt). Tous les 4 tuyaux : porte QUIZ
  (vert HAUT = A, rouge BAS = B, +2 ; mauvaise réponse = -1 vie).
  La pancarte s'affiche EN AVANCE (porte encore hors écran, kicker jaune, gros texte)
  pour avoir le temps de lire.
- Biomes tous les 10 pts : Fournil, Champs de Blé, Nuit, Moulin.
- Miettes, textes flottants +1/+2, tremblement d'écran à la mort, flash vert/bonne réponse.
- Médailles : 10+ bronze, 20+ argent, 30+ or, 40+ légende. Record + skin en `localStorage`.
- Pause (P/bouton, auto-pause si onglet caché), son 8-bit coupable (M), plein écran (F).

## Skins (32, SANS ailes)
Déblocage en 2 temps : **SCORE record** atteint, puis **VRAIE RECETTE ramassée en vol en 1 partie normale**.
Des ingrédients (🌾🍫🧈🫐…) dérivent au hasard dans le niveau, style Subway Surfers :
vole dedans pour les attraper (pastille blanche + SFX). Apparitions RARES (toutes les ~5-7 s,
jusqu'à ~2,5x plus lentes pour les pains légendaires, max 2 en vol) avec un léger
aimant de proximité : chaque ingrédient compte, le déblocage se mérite. Le HUD suit le panier
(avec ✓ par ingrédient complet), le menu et la galerie affichent la recette
(ex. macaron = 2🍬 + 2🌰 + 2🥚). Panier remis à zéro à chaque partie et après chaque
déblocage (1 recette complète par pain, pas de déblocage en cascade).
Une fois la recette terminée : animation **PAIN DÉBLOQUÉ !** (confettis + panneau, ÉQUIPER / CONTINUER,
jeu en pause pendant la fête, reprise protégée).
0 Baguette, 4 Pain de mie, 8 Chouquette, 12 Croissant, 18 Cookie, 21 Fougasse,
24 Pain au chocolat, 27 Muffin myrtille, 30 Macaron, 34 Pain aux raisins, 38 Éclair,
42 Pain d'épices, 48 Brioche, 54 Pain complet, 60 Donut, 64 Chausson pommes,
68 Millefeuille, 72 Pain aux noix, 75 Bretzel, 82 Pain suisse, 90 Brûlée,
95 Torsadée, 100 Paris-Brest, 105 Croissant amandes, 110 Fantôme,
120 Pavé céréales, 130 Arc-en-ciel, 140 Couronne, 150 Or,
160 Étoiles, 185 Comète, 220 Cosmique ★.
Muffin + bretzel redessinés. Recettes thématiques par pain.

## Sauvegarde (code unique)
💾 SAUVER / 📂 CHARGER dans le menu : génère un CODE UNIQUE ILLISIBLE (JSON
best+skin+recettes, hash FNV + XOR + base64url, contrôle d'intégrité).
Le jeu LIT le code et dit à qui il est : fiche RECORD + nb pains + pain équipé + date.
TÉLÉCHARGER (.txt), COPIER, coller ou CHOISIR UN FICHIER, VÉRIFIER puis CONFIRMER
(remplace la progression). Codes modifiés/corrompus refusés.

## Sons
SFX : select, nope (mauvaise réponse), biome (nouveau lieu), ramasse, unlock…
+ boucle musicale 8-bit procédurale discrète (mélodie triangle + basse, menu/jeu/skins).
Coupée par M comme les autres sons.

## Questions : 152 (CAP Boulanger).

## Etats
`menu` (titre, record, aperçu + flèches, JOUER, SKINS) -> `skins` (grille) -> `jeu` <-> `pause` -> `mort` (médaille, record, Rejouer + Menu).
