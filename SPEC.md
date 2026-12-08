# nier-bench : benchmark intégré pour NieR:Automata (NAMS / YoRHa Protocol)

Spec de travail pour un agent de code (prévue pour être exécutée phase par phase par un modèle rapide, par exemple
Sonnet). Tout ce qui est marqué **[VÉRIFIÉ]** a été constaté sur la machine de l'utilisateur pendant le projet
`nier-fsr-yp` ; **[HYPOTHÈSE]** doit être vérifié avant d'être utilisé ; **[DÉCISION UTILISATEUR]** demande une
réponse de l'utilisateur avant d'avancer.

---

## 0. Règles de travail (à lire avant toute action)

Ces règles valent pour toute la durée du projet. Elles priment sur les habitudes par défaut de l'agent.

1. **Langue.** Parler à l'utilisateur en français simple, avec les accents. Notes (`notes/`) et commentaires du code en
   français, comme dans `nier-fsr-yp`. README, messages de l'interface du benchmark et rapport HTML en **anglais**.
2. **Commits.** Auteur : Malek Bouzarkouna (configuration git locale). **Aucune ligne `Co-Authored-By`** dans les
   messages de commit, même si l'environnement le propose. Un commit par étape cohérente, puis `git push` sur `master`.
3. **Le jeu de l'utilisateur.**
   - Toujours **demander l'accord** (outil de question) avant chaque prise en main du jeu : dire combien de lancements,
     combien de minutes, ce qui sera fait, et rappeler de ne toucher ni au clavier ni à la souris.
   - Ne jamais fermer le jeu de l'utilisateur : s'il est ouvert, lui demander de le fermer (Alt+F4).
   - À la fin d'une prise en main, écrire « tu peux reprendre ».
   - Ne jamais sauvegarder dans le jeu. Ne jamais écrire dans un emplacement de sauvegarde sans l'accord prévu en § 6.
   - Ne jamais modifier les réglages de l'utilisateur (`lodmod.toml`, `nier_fsr.json`, `SystemData.dat`,
     `Graphic.ini`) en dehors d'un lancement du benchmark, qui les copie avant et les **remet à l'identique** après
     (vérification par empreinte SHA-256).
4. **Honnêteté.** Ne jamais présenter une fonction comme « marche » sans l'avoir vue marcher en jeu. Toujours dire ce
   qui n'est pas vérifié. Un chiffre sans sa marge d'erreur est présenté comme tel.
5. **Arrêt et question** (en français, avec les options et une recommandation) si : une phase bloque après deux
   approches ; une mesure varie de plus de 5 % entre deux lancements identiques ; le jeu plante ou fige sans cause
   comprise ; une étape demande d'écrire dans la mémoire du jeu d'une façon non prévue par cette spec.
6. **Pas de données personnelles** dans le dépôt : aucun chemin contenant le nom d'utilisateur Windows dans les
   fichiers commités (les chemins machine vont dans `config/local.toml`, ignoré par git), aucune sauvegarde de jeu.
7. **Pas de reprise du contenu d'un autre jeu.** « À la manière de Cyberpunk 2077 ou God of War » veut dire : le
   même *principe* (une séquence de scènes scriptées, reproductible, qui produit un rapport). Aucun nom, logo, visuel
   ni texte de ces jeux dans le projet.

---

## 1. Objectif

Un benchmark **reproductible et complet** pour NieR:Automata (version Steam, lancée par NAMS / YoRHa Protocol), comme
ceux intégrés aux jeux récents : on lance une commande, le jeu démarre, une suite de scènes préparées se déroule sans
intervention, puis un rapport donne les performances, la stabilité de l'image et la comparaison avec les lancements
précédents.

Usages visés, par ordre de priorité :

1. **Comparer des réglages** du plugin `nier-fsr-yp` (FSR 4 / 3.1, modes, génération d'images, masque réactif, vitesse
   des objets) et de NAMS (`render_scale`, ombres, LOD…) avec des chiffres fiables (moyenne, 1 % bas, 0,1 % bas,
   à-coups, temps GPU, coût de FSR, latence estimée, mémoire vidéo).
2. **Détecter les régressions** : un nouveau build du plugin est-il plus lent, plus saccadé, ou change-t-il l'image ?
3. **Mesurer la qualité d'image** (netteté, scintillement, traînées) d'un réglage à l'autre, sur des images prises
   exactement au même endroit.
4. Servir de base aux questions laissées ouvertes par `nier-fsr-yp` (voir § 13).

Non-objectifs : mesurer d'autres jeux ; distribuer des sauvegardes ; tricher sur la partie du joueur.

---

## 2. Ce qui existe déjà (projet `nier-fsr-yp`, `D:\Projet\nier-fsr-yp`)

Le benchmark réutilise ce que `nier-fsr-yp` a appris. **Lire ces fichiers avant d'écrire du code** :

| Sujet | Fichier dans `nier-fsr-yp` | À retenir |
|---|---|---|
| Machine, chemins du jeu et de YP | `SPEC.md` §2-3 | **[VÉRIFIÉ]** voir § 3 ci-dessous |
| ABI des plugins NAMS | `notes/abi_plugin.md`, `src/entry/nams_abi.h`, `src/entry/plugin.cpp` | table de plugin, `+0x28` = 6 threads obligatoire, nom obligatoire |
| Interception D3D12 (vtables) | `src/hooks/patch.cpp`, `src/hooks/slots.h`, `src/hooks/d3d12_hooks.cpp` | patch de vtable qui garde l'ancien pointeur |
| Caméra lue dans les constantes | `src/camera/camera.cpp`, `notes/rendu.md` | position, axes, FOV, near/far par image |
| Temps d'image, segments | `src/diag/bench.cpp`, `tools/trial/bench_report.py` | moyenne, 1 %, 0,1 %, pire, à-coups |
| Temps GPU d'un passage | `src/fsr/upscaler.cpp` (requêtes timestamp), `src/capture/passtime.cpp` | timestamps par passe |
| Pilotage du jeu (clavier, souris, capture) | `tools/gamectl.py` | **refuse d'agir si NAMS n'est pas au premier plan** |
| Lancement et chargement d'une sauvegarde | `tools/trial/trial.ps1` | raccourci Bureau, navigation au menu, vérification de l'écran de confirmation par pixels |
| Marche en boucle fermée vers un point | `tools/trial/goto_spot.py` | position lue dans le journal, précision ±6 m |
| Copies de sécurité et vérification | `tools/trial/trial.ps1` (blocs `try/finally`) | sauvegardes, réglages, `lodmod.toml`, empreintes |
| Option Blur forcée en mémoire | `src/fsr/blur_force.cpp` | exemple de recherche/écriture prudente en mémoire du jeu |
| Chien de garde (blocages) | `src/diag/log.*` (`diag::watch`) | piles des threads quand le jeu fige |
| Mesures déjà faites | `notes/p6_mesures.md`, `notes/benchmark.md` | bruit d'un lancement à l'autre < 1 FPS sur la moyenne |

Le code peut être **copié et adapté** dans `nier-bench` (même auteur, même licence). Indiquer en tête de chaque
fichier copié : `// Repris de nier-fsr-yp (<chemin>), adapté pour nier-bench.`

Leçons de `nier-fsr-yp` à ne pas oublier :

- Juste après un chargement, le jeu est **limité à 60 FPS pendant environ 2 minutes** (option NAMS
  `fps_cap_in_events`) : toute mesure doit attendre la fin de cette limite, ou la détecter (FPS bloqué à 60).
- Les attentes fixes (« 45 s de chargement ») cassent dès que la machine est plus lente : détecter les états
  (§ 8.3) au lieu d'attendre à l'aveugle.
- Une fenêtre au premier plan qui change (Discord, notification) doit **arrêter** le scénario, pas envoyer des
  touches ailleurs.
- Un PC qui vient de redémarrer n'a pas encore Steam : vérifier que `steam.exe` tourne avant de lancer.
- Un mot du journal (« introuvable ») a déjà déclenché un faux arrêt : les motifs d'arrêt sont des **codes
  explicites** émis par nos propres outils, jamais des mots cherchés dans des journaux tiers.
- PowerShell 5.1 : fichiers lus et écrits en UTF-8 explicitement ; pas de here-doc bash pour du code avec `\`.

---

## 3. Environnement **[VÉRIFIÉ]**

| Élément | Valeur |
|---|---|
| OS | Windows 11 Pro (build 26300), terminal de l'agent sans droits administrateur |
| GPU | AMD Radeon RX 7700 XT (RDNA 3, 12 Go) |
| Écran principal | MSI MAG 274Q X24, 2560x1440, 240 Hz ; écran secondaire XB253Q (attention : le jeu s'y est déjà ouvert) |
| Jeu | Steam, `C:\Program Files (x86)\Steam\steamapps\common\NieRAutomata` |
| Config NAMS | `<jeu>\nams\lodmod.toml` ; réglages du plugin FSR : `<jeu>\nams\_internal\nier_fsr.json` |
| Launcher YP 4.0.1 | `D:\Download\YoRHa Protocol Launcher (Windows) 772 4.0.1 2026-11-23T12-07Z uhO0pkPVW\YoRHa Protocol Launcher\` |
| Plugins NAMS | `<launcher>\assets\bins\plugins\` ; journal NAMS : `<launcher>\assets\bins\logs\nams.log` |
| Lancement | raccourci Bureau « NieR Automata (YoRHa Protocol) » |
| Sauvegardes | `%USERPROFILE%\OneDrive\Documents\My Games\NieR_Automata\` (`SlotData_0.dat`, `SlotData_1.dat`, `SlotData_2.dat`, `GameData.dat`, `SystemData.dat`, `Graphic.ini`) |
| Outils | MSVC 14.51 (Build Tools 2026), CMake, Python 3.12, `gh` (compte GitHub `Tinshea`) |

Ces chemins ne sont **jamais** écrits en dur dans le code commité : ils vont dans `config/local.toml` (modèle
commité : `config/local.example.toml`), avec détection automatique quand c'est possible (registre Steam,
`%USERPROFILE%`, recherche de `NAMS.exe`).

Attention : le dossier des sauvegardes est dans **OneDrive**, et Steam Cloud synchronise les sauvegardes du jeu
**[HYPOTHÈSE à vérifier en B0 : Steam Cloud actif pour NieR]**. Toute écriture dans ce dossier peut être envoyée en
ligne. D'où la règle du § 6.

---

## 4. Vue d'ensemble

```
nierbench (CLI Python)            jeu (game.bin dans NAMS)
 ├─ preflight, copies de sécurité   ├─ nier_fsr.dll  (plugin FSR, optionnel, piloté par nier_fsr.json)
 ├─ écrit la configuration testée   └─ nier_bench.dll (sonde du benchmark, plugin NAMS)
 ├─ lance le jeu ───────────────────────┐   ├─ temps d'image, temps GPU, mémoire vidéo
 ├─ PresentMon (ETW) ─ images affichées │   ├─ état du jeu (chargement, menu, en jeu, limite 60 FPS)
 ├─ pilote le scénario ◄── canal nommé ─┘   ├─ caméra (position, direction) et marqueurs de segments
 │                                          ├─ caméra imposée (trajectoire), si la phase B4 aboutit
 ├─ restaure tout, vérifie les empreintes   └─ captures de l'image (backbuffer) pour la qualité d'image
 └─ analyse → results/<run>/ (JSON, CSV, PNG) → rapport HTML + comparaison
```

Trois sources de mesures, qui se recoupent :

1. **PresentMon** (Intel, open source, ETW, hors du processus du jeu) : référence pour les images **présentées et
   affichées** (y compris les images générées par la génération d'images), le temps GPU occupé, la latence estimée.
2. **La sonde `nier_bench.dll`** : ce qui n'est visible que de l'intérieur (état du jeu, caméra, segments, temps GPU
   par image et par passe, mémoire vidéo, captures exactes).
3. **Le journal de `nier_fsr.dll`** quand il est présent : coût de FSR, version, mode, vitesse des objets envoyée,
   images intercalées (lignes déjà existantes, voir § 9.4).

---

## 5. Arborescence du dépôt

```
nier-bench/
  README.md              présentation (anglais), bannière, badges, résultats d'exemple
  SPEC.md                ce document
  LICENSE                PolyForm Noncommercial 1.0.0 (même notice que nier-fsr-yp)
  .gitignore             build/, results/, config/local.toml, saves/, *.dat, __pycache__/
  assets/                bannière, captures du rapport
  config/
    local.example.toml   chemins machine (modèle)
    matrix.example.toml  matrice de configurations à tester
  scenes/                une scène = un fichier TOML (§ 7)
  presets/               quick.toml, standard.toml, full.toml, iq.toml, latency.toml
  probe/                 sonde C++ (plugin NAMS nier_bench.dll), CMake
    src/ entry/ hooks/ ipc/ timing/ camera/ capture/ state/
    tests/
  runner/                CLI Python « nierbench »
    nierbench/ __main__.py preflight.py safety.py game.py input.py presentmon.py ipc.py
               scenario.py metrics.py iq.py report.py compare.py sysinfo.py
    tests/
  report/template/       gabarit HTML du rapport (un seul fichier, sans réseau)
  tools/                 outils de mise au point (relevés de mémoire, calibration)
  notes/                 notes de travail en français (une par phase : b0_bilan.md, ...)
  results/               (ignoré) un dossier par lancement
  saves/                 (ignoré) sauvegardes des scènes, fournies par l'utilisateur
```

Dépendances Python (fichier `runner/pyproject.toml`, versions figées) : `numpy`, `Pillow`, `tomli-w`, `jinja2`,
`scipy` (statistiques), `flip-evaluator` ou portage de FLIP (§ 10.2) **[à confirmer en B5]**. Aucun service en ligne.
Les graphiques du rapport sont générés en SVG par le code (pas de CDN).

---

## 6. Sécurité des données de l'utilisateur

C'est la partie la plus importante : le benchmark touche aux sauvegardes et aux réglages d'un vrai joueur.

### 6.1 Emplacement dédié **[DÉCISION UTILISATEUR]**

Le jeu charge les scènes depuis un emplacement de sauvegarde. Deux options, à faire choisir à l'utilisateur en B0 :

- **A (recommandée) : un emplacement dédié.** L'utilisateur réserve un emplacement (par exemple le 3e,
  `SlotData_2.dat`) au benchmark. Le benchmark y copie la sauvegarde de la scène avant chaque scène. Les autres
  emplacements ne sont jamais écrits. Steam Cloud et OneDrive verront changer ce seul fichier, ce qui est sans risque.
- **B : échange temporaire.** Le benchmark copie la sauvegarde de la scène dans l'emplacement voulu, puis remet le
  fichier d'origine à la fin. Risque : si le jeu ou Steam synchronise pendant le lancement, la sauvegarde de scène
  peut partir dans le cloud. À déconseiller.

Avant la toute première écriture : demander l'accord explicite, avec le nom du fichier qui sera écrit.

`GameData.dat` et `SystemData.dat` ne sont **jamais** remplacés ; `SystemData.dat` ne peut être modifié que par une
option de réglage du benchmark prévue en § 9.2, et il est remis à l'identique ensuite.

### 6.2 Cycle de sécurité de chaque lancement

Module `runner/nierbench/safety.py`, utilisé par tous les lancements :

1. **Preflight** : jeu fermé (`NAMS.exe`, `game.bin` absents), Steam lancé, espace disque > 2 Go, aucun fichier
   `nier_bench_*.flag` ou `nier_fsr_*.flag` oublié dans `plugins\`, PresentMon présent, sonde installée et à jour
   (même empreinte que le build).
2. **Copie** horodatée dans `backup/<horodatage>/` (hors dépôt, dossier configuré) : dossier des sauvegardes
   complet, `lodmod.toml`, `nier_fsr.json` (ou son absence), `nams.toml`. Empreintes SHA-256 dans `manifest.json`.
3. **Écriture** de la configuration testée (§ 9).
4. Lancement, scénario, mesures (dans un `try`).
5. **Toujours** (`finally`, et aussi au démarrage suivant si le processus précédent a été tué) : fermer le jeu lancé
   par le benchmark, remettre réglages et fichiers, retirer les fichiers drapeaux, comparer les empreintes. Un fichier
   `backup/PENDING_RESTORE.json` est écrit à l'étape 2 et effacé seulement après une restauration vérifiée : s'il
   existe au démarrage, `nierbench` restaure d'abord et le signale.
6. Rapport de sécurité dans `results/<run>/safety.json` : chaque fichier, empreinte avant, après, identique ou non.
   Toute différence inattendue arrête la série avec le code `E_SAFETY_MISMATCH`.

### 6.3 Garde du clavier et de la souris

Reprendre `gamectl.py` : aucune entrée ni capture si la fenêtre au premier plan n'est pas celle du jeu. Ajouter :
un arrêt si l'utilisateur bouge la souris ou tape au clavier pendant le scénario (crochet bas niveau en lecture seule,
`WH_KEYBOARD_LL` / `WH_MOUSE_LL`, en ignorant nos propres entrées marquées par `dwExtraInfo`) → code
`E_USER_INPUT`, le scénario s'interrompt proprement et le rapport indique la scène touchée.

---

## 7. Les scènes

### 7.1 Principe

Un jeu qui a son propre benchmark rejoue une séquence construite par ses développeurs, avec une caméra
scriptée. Ici, on ne peut pas ajouter de contenu au jeu : une **scène** est donc une sauvegarde à un endroit choisi,
plus un script d'actions, plus une méthode pour rendre le point de vue reproductible. Trois méthodes, de la plus
reproductible à la moins reproductible :

| Méthode | Reproductibilité | Dépend de |
|---|---|---|
| **Caméra imposée** : la sonde impose une trajectoire de caméra (positions et directions clés, interpolées dans le temps) | image identique d'un lancement à l'autre (hors effets aléatoires) | phase B4 réussie |
| **Cinématique en temps réel** : une sauvegarde juste avant une cinématique rendue par le moteur ; on la déclenche, on mesure, on quitte sans sauvegarder | caméra identique, scène identique | une telle sauvegarde, détection des vidéos pré-rendues |
| **Parcours piloté** : 2B est déplacé en boucle fermée sur des points de passage (comme `goto_spot.py`) | ±1 à 6 m, timing variable | rien de plus |

Chaque scène déclare sa méthode ; un scénario peut en combiner (parcours piloté pour arriver, caméra imposée pour
mesurer).

### 7.2 Scènes proposées

Les sauvegardes sont faites **par l'utilisateur** dans sa partie (procédure en § 7.4). Liste de départ, à confirmer
avec lui selon où il en est dans le jeu **[DÉCISION UTILISATEUR]** :

| Id | Lieu | Ce qu'elle charge | Pourquoi |
|---|---|---|---|
| `park_fireworks` | Parc d'attractions, point de vue des feux d'artifice | transparents, particules, lumières | masque réactif, traînées. **Sauvegarde rapide déjà existante** [VÉRIFIÉ], trajet connu (`goto_spot.py`) |
| `resistance_camp` | Camp de la Résistance | intérieur, PNJ, petites lumières | scène de référence de `nier-fsr-yp` (P0 à P2) |
| `city_ruins_overlook` | Ville en ruines, point haut | végétation, longue distance, LOD, ombres | coût du rendu de la géométrie, scintillement de l'herbe |
| `desert` | Désert | grandes surfaces, brume de chaleur, lumière forte | exposition, bruit, ombres lointaines |
| `forest` | Royaume de la forêt | feuillage dense, alpha | transparences, qualité des fins détails |
| `flooded_city` | Ville engloutie | eau, réflexions | réflexions écran, stabilité |
| `combat_arena` | Un combat répétable (arène du Colisée, ou ennemis qui réapparaissent) | effets d'attaques, nombreux objets mobiles | vitesse des objets, traînées, charge CPU ; **mesure statistique** (non déterministe) |
| `cutscene_realtime` | Juste avant une cinématique en temps réel courte | caméra du jeu, personnages | séquence parfaitement reproductible |

### 7.3 Format d'une scène (`scenes/<id>.toml`)

```toml
id = "park_fireworks"
title = "Amusement Park — fireworks"        # anglais, affiché dans le rapport
save = "park_fireworks.dat"                 # dans saves/, empreinte SHA-256 dans scenes/saves.lock
load_method = "menu"                        # menu (Load Game) ; voir § 8.2
expected_spawn = { position = [646.7, 14.3, 375.6], tolerance_m = 8.0 }   # sinon E_WRONG_SPAWN
wait_after_load = "until_uncapped"          # attendre la fin de la limite à 60 FPS (§ 8.3)
deterministic = true

[[steps]]                                    # exécutés dans l'ordre
kind = "walk_to"                             # parcours piloté en boucle fermée
target = [646.7, 14.3, 375.6]
final_forward = [0.87, 0.18, -0.46]
timeout_s = 120

[[steps]]
kind = "segment"                             # mesure
name = "fireworks_static"
duration_s = 30
camera = "hold"                              # hold | path:<fichier> | game
iq_capture = { every_s = 5, count = 6 }      # captures pour la qualité d'image (§ 10)

[[steps]]
kind = "segment"
name = "camera_pan"
duration_s = 12
camera = "path:paths/park_pan.toml"          # trajectoire imposée (B4) ; sinon input = "mouse 3000 0 12000"
input_fallback = "mouse 3000 0 12000"
```

Types d'étapes : `walk_to`, `segment`, `input` (suite d'actions `gamectl`), `wait`, `trigger_cutscene`
(une touche, puis attente du début de la cinématique), `toggle` (bascule d'une option en cours de lancement via les
fichiers `*_pause.flag` de `nier_fsr`, pour les comparaisons A/B dans un même lancement), `screenshot`.

### 7.4 Procédure pour l'utilisateur (à écrire dans le README)

1. Aller à l'endroit dans sa partie, sans ennemi proche (sauf `combat_arena`), caméra tournée vers la vue voulue.
2. Sauvegarder dans l'emplacement dédié (§ 6.1).
3. Lancer `nierbench scene capture <id>` : le benchmark copie la sauvegarde dans `saves/<id>.dat`, relève la
   position (via la sonde, jeu ouvert) et l'écrit dans la scène. Le jeu de l'utilisateur n'est pas fermé.

---

## 8. Le lanceur (`runner/`, CLI `nierbench`)

### 8.1 Commandes

```
nierbench doctor                       vérifie l'environnement (§ 6.2.1) et explique chaque problème
nierbench run --preset standard        une série complète ; --matrix config/matrix.toml ; --repeat 3
nierbench run --scene park_fireworks   une seule scène, pour la mise au point
nierbench scene capture <id>           crée ou met à jour une scène depuis le jeu ouvert (sans fermer le jeu)
nierbench report results/<run>         régénère le rapport
nierbench compare <run A> <run B>      comparaison avec intervalles de confiance et verdict
nierbench restore                      restauration de secours (PENDING_RESTORE.json)
nierbench list                         lancements passés, avec configuration et date
```

Codes de sortie : 0 succès ; 2 arrêt de sécurité ; 3 environnement invalide ; 4 scène échouée (le reste continue
sauf `--fail-fast`). Chaque arrêt porte un code `E_*` (liste dans `runner/nierbench/errors.py`), jamais un mot
cherché dans un journal tiers.

### 8.2 Lancement et chargement

- Lancer par le raccourci configuré (même méthode que `trial.ps1`), attendre la fenêtre de NAMS (titre et processus),
  la placer sur l'**écran principal** (§ 3 : elle s'est déjà ouverte sur le second), vérifier la résolution.
- Navigation dans le menu titre → Load Game → emplacement dédié → confirmation, en **vérifiant chaque écran** avant
  d'appuyer (état publié par la sonde, § 8.3 ; à défaut, test de pixels comme `trial.ps1`).
- **[HYPOTHÈSE, à étudier en B4]** charger directement une sauvegarde depuis la sonde (fonction de chargement du jeu)
  pour ne plus naviguer dans les menus. Ne pas le faire sans accord (§ 0.5).

### 8.3 États du jeu

La sonde publie un état, le lanceur attend des états au lieu d'attendre des durées :

| État | Détection (à établir en B2, en commençant par la plus simple) |
|---|---|
| `boot` | sonde chargée, pas encore de swap chain |
| `title` / `menu` | pas de pré-passe de profondeur 3D dans l'image (méthode de `nier-fsr-yp` : pipelines vus), ou interface seule |
| `loading` | écran de chargement : peu de passes, image majoritairement noire, caméra absente |
| `gameplay` | caméra continue, pré-passe de profondeur présente |
| `gameplay_capped` | `gameplay` avec des temps d'image collés à 16,67 ms pendant plus de 3 s (limite à 60 FPS) |
| `cutscene` | **[HYPOTHÈSE]** caméra discontinue par plans, ou indicateur en mémoire |
| `video` | vidéo pré-rendue : très peu de dessins, une seule texture plein écran |
| `paused` | menu pause : interface pleine page par-dessus la scène |

### 8.4 PresentMon

- Utiliser **PresentMon 2.x en ligne de commande** (licence MIT, Intel) téléchargé par `nierbench doctor` dans
  `tools/presentmon/` depuis la version GitHub officielle, avec **vérification de l'empreinte** notée dans
  `config/presentmon.lock`. Ne pas le commiter.
- Capture : `--process_name game.bin --output_file ... --v2_metrics --track_gpu_telemetry` **[options à vérifier
  avec `--help` de la version téléchargée]**. ETW peut demander d'être membre du groupe « Performance Log Users » ou
  des droits administrateur : le vérifier en B0 ; sinon documenter la commande à lancer par l'utilisateur
  (`! <commande>`), sans jamais lui demander son mot de passe.
- Colonnes utilisées : `MsBetweenPresents`, `MsBetweenDisplayChange` (images affichées, génération d'images
  comprise), `MsGPUBusy`, `MsGPUWait`, `MsCPUBusy`, `MsCPUWait`, `MsDisplayLatency` / `MsAllInputToPhotonLatency`
  selon la version, `FrameType` (images générées), télémétrie GPU (fréquence, température, puissance, mémoire)
  si disponible pour AMD.
- Synchronisation avec les segments : la sonde horodate chaque début et fin de segment avec `QueryPerformanceCounter` ;
  PresentMon donne `CPUStartQPC` : découper le CSV sur ces bornes.

---

## 9. La sonde `nier_bench.dll` (`probe/`)

### 9.1 Chargement et cohabitation

- Plugin NAMS comme `nier_fsr.dll` (même ABI, table avec nom `nier_bench`, version, `+0x28` = 6).
- **Cohabitation avec `nier_fsr.dll`** : les deux plugins remplacent des entrées de vtables D3D12/DXGI. Le
  patch de `nier-fsr-yp` garde l'ancien pointeur et l'appelle : un deuxième patch par-dessus s'enchaîne donc
  correctement, **à condition** qu'aucun des deux ne repatche plus tard la même entrée. Règles :
  - la sonde ne patche que le strict nécessaire : `Present`/`Present1` de la swap chain (le **wrapper** de
    `nier_fsr` quand la génération d'images est active), `ExecuteCommandLists` de la file graphique,
    `CreateGraphicsPipelineState` (états du jeu) ;
  - test obligatoire en B1 : avec et sans `nier_fsr.dll`, avec et sans génération d'images, les deux journaux doivent
    montrer des compteurs d'images égaux et aucun avertissement du vérificateur d'AMD ;
  - si l'enchaînement pose problème, solution de repli : la sonde ne patche rien de D3D12 et se contente de
    PresentMon + d'une **interface partagée** que `nier_fsr` publierait (bloc de mémoire nommé, § 9.4). Ce repli
    demande un changement dans `nier-fsr-yp` : à proposer à l'utilisateur.
- Coût : la sonde doit coûter **moins de 0,1 ms par image** hors captures (mesuré en B1 : même scène, sonde
  présente et absente, 3 lancements chacun).

### 9.2 Mesures internes

| Mesure | Méthode |
|---|---|
| Temps d'image CPU | QPC à chaque `Present` |
| Temps GPU de l'image | requêtes timestamp sur la file graphique : début de la première command list après `Present`, fin juste avant ; relues avec 3 images de retard (méthode de `upscaler.cpp`) |
| Temps GPU par passe (option `--passes`) | reprise de `passtime.cpp` (timestamps autour des passes reconnues) ; coûteux, seulement dans un segment dédié |
| Mémoire vidéo | `IDXGIAdapter3::QueryVideoMemoryInfo` (locale et non locale), une fois par seconde |
| Mémoire du processus | `GetProcessMemoryInfo` |
| Charge CPU par thread du jeu | `GetThreadTimes` sur les threads de `game.bin`, une fois par seconde |
| Caméra | reprise de `camera.cpp` : position, direction, FOV, continuité |
| Dessins et dispatchs par image | compteurs dans les crochets de command list (option) |
| État du jeu | § 8.3 |

### 9.3 Canal avec le lanceur

- Canal nommé `\\.\pipe\nier_bench` (messages JSON, une ligne par message, UTF-8). Commandes du lanceur :
  `hello`, `state?`, `segment_begin <name>`, `segment_end`, `camera_path <json>`, `camera_release`,
  `capture <file> [format]`, `stats?`, `bye`. Événements de la sonde : `state <name>`, `frame_stats <json>` (1/s),
  `segment_result <json>`, `error <code> <texte>`.
- Si le canal est indisponible, la sonde continue à journaliser dans `nier_bench.log` (format de `diag::log`) et
  écrit les segments dans `nier_bench_segments.jsonl` : le lanceur peut toujours relire après coup.
- Le lanceur n'envoie **aucune** entrée clavier pendant qu'il attend une réponse de la sonde (pas de course).

### 9.4 Données de `nier_fsr.dll`

Lire `nier_fsr.log` (lignes déjà présentes, format `AAAA-MM-JJ HH:MM:SS.mmm texte`) :

- `FSR : contexte créé ... version X` ; `FSR : coût A ms en moyenne (préparation, FSR, recopie), B ms au pire` ;
- `génération d'images : N images intercalées sur les M dernières (K attentes)` ;
- `P4 : sur 1500 images, vitesse des objets du jeu envoyée à FSR N fois` ;
- `FSR : mémoire vidéo du contexte X Mo` ; `génération d'images : mémoire vidéo ...`.

Écrire le parseur avec des tests sur des extraits réels (copier quelques journaux de `nier-fsr-yp/tools/trial/out/`
dans `runner/tests/data/`, sans chemin personnel). Optionnel, plus tard : un bloc de mémoire partagée publié par
`nier_fsr` (version, mode, coût GPU de la dernière image) pour éviter de parser du texte.

### 9.5 Caméra imposée (phase B4, recherche)

But : rejouer une trajectoire de caméra identique d'un lancement à l'autre, comme le survol d'un benchmark intégré.

Deux voies, **à essayer dans cet ordre** :

1. **Réécrire la caméra dans la mémoire du jeu** (structure CPU d'où viennent les matrices) : chercher la structure
   (comparer la position lue dans les constantes avec la mémoire du jeu, comme `blur_force.cpp` l'a fait pour les
   réglages), puis y écrire la position et la cible à chaque image, depuis le thread de rendu ou juste avant la mise à
   jour de la caméra. Avantage : le jeu calcule lui-même culling, LOD et ombres pour ce point de vue.
2. **Remplacer les matrices dans les constantes** au moment où elles sont copiées vers le GPU. Inconvénient connu :
   le culling et les LOD du jeu restent ceux de la vraie caméra, donc des objets peuvent manquer ; ne garder cette
   voie que pour de petits mouvements autour de la vraie caméra, et le dire dans le rapport.

Garde-fous : toute écriture en mémoire du jeu est revérifiée (comme `force_at`), désactivée au premier doute, et
annoncée au journal. Le joueur doit rester immobile (aucune entrée) pendant une trajectoire. Fichier de trajectoire :

```toml
# scenes/paths/park_pan.toml : clés (temps en s, position, point visé), interpolation Catmull-Rom
fov_deg = 0         # 0 : FOV du jeu
[[key]] t = 0.0  pos = [646.7, 16.0, 375.6]  look = [660.0, 20.0, 370.0]
[[key]] t = 6.0  pos = [650.0, 17.0, 372.0]  look = [640.0, 22.0, 360.0]
[[key]] t = 12.0 pos = [655.0, 18.0, 380.0]  look = [646.0, 15.0, 390.0]
```

Critère : deux lancements de la même trajectoire donnent des captures dont la différence (FLIP moyen) est inférieure
à celle de deux captures successives de la même scène immobile × 1,5.

Si aucune voie n'aboutit proprement : on garde le parcours piloté et les cinématiques, et on le dit dans le README.

### 9.6 Captures pour la qualité d'image

- Copie du backbuffer (avant interface si possible : `nier_fsr` sait où commence l'interface, P5 ; sinon image
  finale) vers une texture de relecture, écrite en PNG 16 bits ou en EXR **[à choisir en B5]** par un thread à part,
  pour ne pas bloquer le rendu. Les images de la capture sont exclues des statistiques de temps (marquées).
- Rafales : N images consécutives (pour le scintillement et les traînées).

---

## 10. Mesures et statistiques

### 10.1 Performances

Par segment et par configuration :

- FPS moyens **rendus** (`MsBetweenPresents` du jeu) et **affichés** (`MsBetweenDisplayChange`) ; avec la
  génération d'images, les deux diffèrent (environ × 2, constaté dans `nier-fsr-yp`).
- 1 % bas et 0,1 % bas (définition : 1000 / 99e et 99,9e centile du temps d'image, comme `bench.cpp`), médiane,
  écart-type, pire image.
- **À-coups** : images > 2 × la médiane glissante et ≥ 12 ms (définition de `bench.cpp`) ; nombre par minute.
- **Régularité** : écart moyen entre images consécutives (« frame pacing »), part des images à plus de 1,5 × la
  moyenne.
- Temps GPU occupé moyen et 99e centile ; part du temps limité par le GPU ou par le CPU (`MsGPUWait`/`MsCPUWait`).
- Latence estimée (PresentMon), en indiquant que ce n'est pas une mesure de bout en bout.
- Coût de FSR (journal de `nier_fsr`) ; mémoire vidéo (pic et moyenne) ; fréquence, température, puissance GPU si
  disponibles.

Statistiques :

- Chaque configuration est lancée **3 fois** par défaut (`--repeat`), dans un ordre **entrelacé** (A B C A B C…)
  pour répartir la dérive thermique.
- Les 10 premières secondes de chaque segment sont ignorées (préchauffage, compilation de shaders) ; le segment est
  marqué « shader compilation suspected » si une image dépasse 100 ms.
- Intervalle de confiance à 95 % par **bootstrap** sur les lancements (10 000 tirages) pour la moyenne et le 1 % bas.
- Verdict de comparaison : « faster / slower / no measurable difference » seulement si l'intervalle de la différence
  exclut 0 ; seuil de pertinence par défaut 2 %.
- Un lancement dont la moyenne s'écarte de plus de 5 % de la médiane des répétitions est signalé (et la cause est
  cherchée avant de l'écarter ; on ne l'écarte jamais en silence).

### 10.2 Qualité d'image

Seulement sur des segments `deterministic = true` (caméra imposée ou cinématique), ou immobiles :

- **Référence** : la même vue rendue à la meilleure qualité disponible (Native AA de FSR, ou `render_scale` > 1 de
  NAMS si le supersampling est possible **[HYPOTHÈSE à vérifier en B5]**).
- **FLIP** (NVIDIA, licence BSD-3) comme métrique principale (différence perçue), plus **SSIM** et **PSNR** pour
  comparaison. Carte d'erreur FLIP en image dans le rapport.
- **Scintillement temporel** : sur une rafale à caméra immobile, moyenne de la différence absolue de luminance entre
  images consécutives, par zone (végétation, bords) ; plus c'est bas, plus c'est stable.
- **Traînées** : sur une rafale avec un objet mobile (2B qui court, caméra fixe), surface des pixels qui diffèrent de
  la référence au-delà d'un seuil derrière l'objet. Méthode de `nier-fsr-yp` (`tools/trial/trails.py`) comme base.
- **Netteté** : énergie du laplacien sur des zones fixes (méthode existante de `nier-fsr-yp`), comparée à la référence.

Le rapport montre côte à côte des recadrages agrandis (×2, plus proche voisin) des mêmes zones pour chaque
configuration.

### 10.3 Informations système (`sysinfo.py`)

GPU (nom, pilote via `dxdiag /t` ou WMI), CPU, RAM, version de Windows, écran (résolution, fréquence, HDR, VRR),
version du jeu (empreinte de `game.bin`), version de NAMS / YP (`NAMS.exe --version` si disponible), empreinte de
`nier_fsr.dll` et de `nier_bench.dll`, commit git du plugin FSR si on le trouve, contenu de `lodmod.toml` et de
`nier_fsr.json` utilisés. Tout est dans `results/<run>/system.json` et en tête du rapport.

---

## 11. Configurations et préréglages

### 11.1 Matrice (`config/matrix.toml`)

```toml
[base]                       # appliqué à toutes les configurations
lodmod = { render_scale = 1.0 }
nier_fsr = { fsr = true, upscaler = "4", mode = "quality", frame_generation = false, sharpness = "50" }

[[config]]
name = "fsr4_quality"

[[config]]
name = "fsr4_quality_fg"
nier_fsr = { frame_generation = true }

[[config]]
name = "fsr31_quality_fg"
nier_fsr = { upscaler = "3.1", frame_generation = true }

[[config]]
name = "no_fsr"
nier_fsr = { fsr = false }
```

Clés de `nier_fsr.json` connues **[VÉRIFIÉ]** : `fsr`, `upscaler` ("4" | "3.1"), `mode` ("native", "quality",
"balanced", "performance", "ultra_performance"), `sharpness` ("0".."100" par 25), `frame_generation`,
`reactive_mask`, `object_velocity`. Clés de `lodmod.toml` : n'écrire que celles listées dans la matrice, en gardant
le reste du fichier tel quel (remplacement ligne à ligne, comme `trial.ps1`). Une clé inconnue arrête avec
`E_CONFIG_KEY`.

Changer de mode FSR demande un redémarrage du jeu **[VÉRIFIÉ]** ; changer de version de FSR (4 / 3.1) est
immédiat **[VÉRIFIÉ]** : le lanceur peut grouper les configurations qui ne diffèrent que par la version dans un
même lancement (option `--hot-switch`), en le signalant dans le rapport.

### 11.2 Préréglages

| Préréglage | Contenu | Durée visée |
|---|---|---|
| `quick` | 1 scène (`park_fireworks`), 1 configuration, 1 lancement | ~5 min |
| `standard` | 4 scènes déterministes, configurations de la matrice, 3 lancements | selon la matrice |
| `full` | toutes les scènes, combat compris, 3 lancements, passes GPU | long, avertir l'utilisateur |
| `iq` | scènes déterministes, captures et rafales, référence | selon la matrice |
| `latency` | segments immobiles et mouvements, génération d'images on/off | ~15 min |

Avant toute série, le lanceur **affiche la durée estimée** (somme des scènes × configurations × répétitions +
chargements) et l'utilisateur la confirme.

---

## 12. Le rapport

- Un seul fichier `results/<run>/report.html`, autonome (CSS et SVG intégrés, PNG en base64 ou à côté), en anglais.
- En tête : machine, versions, date, préréglage, durée, **avertissements** (sécurité, scènes échouées, écarts > 5 %).
- Résumé : un tableau configuration × scène (FPS affichés moyens, 1 % bas, à-coups/min), meilleure configuration par
  critère.
- Par scène : courbe des temps d'image (toutes configurations superposées), histogramme, tableau détaillé avec
  intervalles de confiance, temps GPU, mémoire vidéo, coût de FSR.
- Qualité d'image : scores FLIP/SSIM/PSNR, cartes d'erreur, recadrages côte à côte, scintillement, traînées.
- Comparaison avec un lancement précédent (`nierbench compare`) : différences et verdicts.
- Données brutes à côté : `summary.json` (schéma versionné, `schema_version = 1`), CSV par segment, journaux.

Le schéma JSON est décrit dans `runner/nierbench/schema.py` et testé : le rapport ne lit que ce schéma.

---

## 13. Questions ouvertes de `nier-fsr-yp` que le benchmark doit pouvoir trancher

1. **Écart de 1,1 ms inexpliqué en mode Quality** (P2) : temps GPU par passe avec `--passes`, FSR coupé contre
   FSR Quality, même trajectoire.
2. **Calibration de la vitesse des objets** (P4) : rafales à caméra fixe avec 2B qui court, image par image,
   comparer le déplacement mesuré dans l'image et la vitesse envoyée.
3. **Masque réactif et vitesse des objets en combat** (P3, P4) : scène `combat_arena`, bascules A/B dans un même
   lancement (`toggle` avec `nier_fsr_p3_pause.flag`, `nier_fsr_p4_pause.flag`).
4. **Latence ressentie avec la génération d'images** (P6) : préréglage `latency`.

---

## 14. Phases et critères d'acceptation

Chaque phase : code, tests, essai en jeu si la phase touche au jeu (avec accord, § 0.3), note `notes/bN_bilan.md`
(fait / pas fait / non vérifié), commit, push, compte rendu à l'utilisateur. Ne pas passer à la suivante sans les
critères atteints, ou sans accord de l'utilisateur pour un écart.

### B0. Fondations (sans le jeu)

- Dépôt, `.gitignore`, `config/local.example.toml`, détection des chemins (§ 3), `nierbench doctor`.
- Module `safety.py` complet (§ 6.2) avec tests sur un faux dossier de sauvegardes (copie, modification, restauration,
  `PENDING_RESTORE.json` après un arrêt simulé).
- Téléchargement de PresentMon avec empreinte ; vérifier s'il tourne sans droits administrateur (capture de 5 s sur
  un processus quelconque).
- Vérifier si Steam Cloud est actif pour NieR (fichier `remotecache.vdf` du jeu dans `Steam\userdata\...\524220\`)
  et le noter.
- Poser la question de l'emplacement dédié (§ 6.1) et des scènes disponibles (§ 7.2).
- ✅ `nierbench doctor` passe ou explique chaque problème ; tests de `safety.py` verts ; décisions de l'utilisateur
  notées dans `notes/b0_bilan.md`.

### B1. Sonde minimale

- `nier_bench.dll` : chargement par NAMS, journal, `Present` (temps CPU), temps GPU par image, mémoire vidéo,
  canal nommé (`hello`, `stats?`, `segment_begin/end`).
- Installation (`probe/install.ps1`, avec copie de l'ancienne version) et désinstallation.
- ✅ Essai en jeu (accord) : la sonde journalise ; compteurs d'images égaux à ceux de `nier_fsr` ; avec FSR 3.1 +
  génération d'images + vérificateur d'AMD, aucun avertissement ; coût de la sonde < 0,1 ms (3 lancements avec,
  3 sans, même scène).

### B2. Lanceur et une scène

- Lancement du jeu, placement de la fenêtre, navigation de menu vérifiée par l'état de la sonde, chargement de
  `park_fireworks`, attente de la fin de la limite à 60 FPS, `walk_to`, deux segments, PresentMon synchronisé,
  fermeture, restauration, `summary.json`.
- États du jeu (§ 8.3) : au moins `title`, `loading`, `gameplay`, `gameplay_capped`, `paused`.
- ✅ `nierbench run --preset quick` réussit 3 fois de suite sans intervention ; les trois moyennes sont à moins de
  2 % l'une de l'autre ; `safety.json` identique partout.

### B3. Matrice, répétitions, rapport

- Matrice, entrelacement, bootstrap, rapport HTML, `compare`, `list`.
- ✅ Une série de 2 configurations × 3 lancements produit un rapport lisible ; `compare` donne « no measurable
  difference » quand on compare deux séries de la même configuration (test A/A), et détecte une différence
  connue (par exemple FSR coupé contre FSR Quality).

### B4. Reproductibilité du point de vue (recherche)

- Caméra imposée (§ 9.5), voie 1 puis voie 2 ; déclenchement d'une cinématique en temps réel ; chargement direct
  (§ 8.2) seulement avec accord.
- ✅ Critère du § 9.5 atteint pour au moins une voie, **ou** arrêt documenté avec les preuves et passage aux autres
  méthodes, avec l'accord de l'utilisateur.

### B5. Qualité d'image

- Captures dans la sonde, rafales, référence, FLIP/SSIM/PSNR, scintillement, traînées, netteté, pages du rapport.
- ✅ Test de cohérence : Native AA contre Ultra Performance donne un FLIP nettement plus haut pour Ultra Performance ;
  deux captures de la même configuration à la même caméra donnent un FLIP proche de 0.

### B6. Scènes complètes et préréglages

- Toutes les scènes fournies par l'utilisateur, `combat_arena` en mode statistique (au moins 5 répétitions,
  dispersion indiquée), préréglages `standard`, `full`, `iq`, `latency`.
- ✅ `standard` tourne sans intervention ; le rapport répond aux questions du § 13 qui sont à sa portée.

### B7. Finitions

- README complet (résultats d'exemple, captures du rapport), `nierbench doctor` qui guide pas à pas, gestion des
  mises à jour du launcher YP (le dossier `bins\` est remplacé : réinstaller la sonde), messages d'erreur clairs.
- ✅ L'utilisateur lance `nierbench run --preset standard` seul, en suivant le README, et obtient un rapport.

---

## 15. Risques

| Risque | Parade |
|---|---|
| Écriture dans une sauvegarde synchronisée (OneDrive, Steam Cloud) | emplacement dédié (§ 6.1), accord explicite, empreintes |
| Deux plugins qui patchent les mêmes vtables | patch minimal, tests B1, repli par PresentMon seul |
| ETW refusé sans droits administrateur | groupe « Performance Log Users », ou commande lancée par l'utilisateur ; sinon mesures de la sonde seules |
| Caméra imposée impossible ou instable | parcours piloté et cinématiques ; dire la marge dans le rapport |
| Variabilité (IA, météo, particules) | répétitions, intervalles de confiance, scènes immobiles pour l'image |
| Limite à 60 FPS après chargement | état `gameplay_capped`, attente détectée |
| Mise à jour du jeu ou de YP | empreintes de `game.bin`, de NAMS et des DLL dans chaque rapport ; adresses en mémoire revérifiées par contenu, jamais utilisées seules |
| Fenêtre sur le mauvais écran, focus perdu | placement forcé, garde de focus, arrêt `E_FOCUS_LOST` |
| L'utilisateur touche le clavier pendant une série | `E_USER_INPUT`, arrêt propre, scène marquée |

---

## Annexe A. Format de `summary.json` (version 1, extrait)

```json
{
  "schema_version": 1,
  "run_id": "2026-12-08T14-03-12_standard",
  "system": { "gpu": "AMD Radeon RX 7700 XT", "driver": "...", "game_bin_sha256": "...", "nier_fsr_sha256": "..." },
  "preset": "standard",
  "configs": [ { "name": "fsr4_quality_fg", "lodmod": { "render_scale": 1.0 }, "nier_fsr": { "upscaler": "4" } } ],
  "runs": [
    {
      "config": "fsr4_quality_fg", "repeat": 1, "scene": "park_fireworks",
      "segments": [
        {
          "name": "fireworks_static", "seconds": 30.0, "frames_rendered": 2790, "frames_displayed": 5580,
          "fps_rendered": { "mean": 93.0, "p1_low": 77.5, "p01_low": 63.0 },
          "fps_displayed": { "mean": 186.0 },
          "frame_ms": { "median": 10.7, "p99": 12.9, "max": 24.2 },
          "hitches_per_min": 2.0, "gpu_busy_ms": { "mean": 9.8 },
          "fsr_cost_ms": 2.6, "vram_mb": { "peak": 7420 },
          "flags": ["shader_compilation_suspected"]
        }
      ]
    }
  ],
  "safety": { "all_identical": true }
}
```

## Annexe B. Liste des codes d'arrêt (à compléter)

`E_SAFETY_MISMATCH`, `E_GAME_RUNNING`, `E_STEAM_NOT_RUNNING`, `E_FOCUS_LOST`, `E_USER_INPUT`, `E_WRONG_SPAWN`,
`E_LOAD_TIMEOUT`, `E_UNEXPECTED_SCREEN`, `E_PROBE_MISSING`, `E_PROBE_VERSION`, `E_PRESENTMON`, `E_CONFIG_KEY`,
`E_GAME_EXITED`, `E_FROZEN` (aucune image depuis 10 s : piles des threads relevées comme dans `nier-fsr-yp`).
