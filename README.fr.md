# Ports Launcher

<p align="center">
  <img src="screenshot-fullscreen.webp" alt="Ports Launcher en mode plein écran" width="69%">
  <img src="screenshot-windowed.webp" alt="Ports Launcher en mode fenêtré" width="29.1%">
</p>

*[Read in English](README.md) · [日本語で読む](README.jp.md) · [阅读中文版](README.zh-CN.md)*

> [!IMPORTANT]
> **Ports Launcher lui-même ne distribue aucun fichier de jeu, ROM, ISO, ni aucun autre asset protégé par le droit d'auteur.** Chaque entrée du catalogue n'installe jamais que le *code* du recomp/source-port — un build open-source publié par le dépôt du projet lui-même — sauf les entrées Steam, que Steam installe lui-même depuis ton propre compte. Toute donnée originale de jeu nécessaire reste à fournir toi-même, depuis ta propre copie acquise légalement ; Ports Launcher n'embarque, ne télécharge, n'héberge et ne renvoie jamais vers ces données, nulle part.

Une bibliothèque/installateur léger pour les portages de jeux non-officiels : parcours un catalogue, installe directement depuis une release GitHub/GitLab/Forgejo (ou un lien de téléchargement direct), lance, et garde tout à jour depuis une seule fenêtre. Écrit en Rust et [Slint](https://slint.dev), entièrement navigable au clavier *et* à la manette, rien à installer séparément (un 7-Zip minimal est fourni à côté de l'exécutable pour extraire les releases des ports).

Tu veux voir ton projet dans le catalogue ? Demande sur le [serveur Discord](https://ports-launcher.nyaruhodo.com/discord).

## Fonctionnalités

- Bibliothèque pilotée par catalogue (`catalog.json`), fusionné avec tes propres catalogues (tout `.json` dont le nom contient `catalog`)
- Installation en un clic : télécharge automatiquement le bon asset de release pour ton architecture
- Mise à jour automatique par défaut — désactivable port par port depuis le bouton **Mettre à jour** du panneau Info
- Ports Launcher vérifie aussi ses propres nouvelles versions — le bouton **GitHub** du pied de page devient **Mettre à jour** quand une nouvelle version du launcher lui-même est sortie ; les mises à jour sont désactivables, ou peuvent être forcées immédiatement, depuis ◯ Réglages
- Panneau Info par port : version/tag installé, instructions d'installation (texte sélectionnable/copiable), et liens en un clic vers le site, la page de mods, le dossier d'installation et le(s) dossier(s) de sauvegarde
- Bouton **Sélectionner une version** dans le panneau Info — choisis parmi les dernières releases GitHub/GitLab/Forgejo et installe-en une autre que la dernière, ou force une mise à jour immédiatement ; désactive aussi la mise à jour automatique pour ce port, réactivable à tout moment
- Bouton **Installer les extras** dans le panneau Info — installe des pré-configurations optionnelles pour un port quand elles sont disponibles, en écrasant celles déjà en place
- Désinstallation en un clic, en préservant ta sauvegarde si elle vit dans le dossier même du port ; le visuel de la boîte est téléchargé une fois puis mis en cache localement
- Bouton **Copie de sauvegardes** dans ◯ Réglages pour exporter en un clic les sauvegardes de tout le catalogue vers un `.zip` daté (voir [Sauvegardes de jeux](#sauvegardes-de-jeux) pour les deux mécanismes)
- Suivi du temps de jeu — le temps cumulé et la date de dernière partie de chaque port apparaissent dans son panneau Info, avec un bouton **Réinitialiser le temps de jeu** pour remettre le compteur à zéro si besoin
- Le catalogue liste tes ports les plus récemment joués en premier
- Interrupteur **Discord Rich Presence** dans ◯ Réglages (désactivé par défaut) — affiche le jeu auquel tu joues sur ton profil Discord tant qu'il tourne
- Mode « Bibliothèque » plein écran (`Alt+Entrée`) — tous les ports *installés* sous forme de grille de cartes, façon Steam Big Picture
- Navigation manette complète (XInput) *et* navigation clavier complète (flèches, Entrée, Échap) partout dans l'appli, y compris dans chaque dialogue — parcourir, installer, lancer, ouvrir les infos, choisir un fichier/exécutable, et sortir, à la manette comme au clavier
- Plus de 100 thèmes de couleur prêts à l'emploi, changeables en direct depuis le sélecteur intégré à ◯ Réglages avec aperçu instantané
- Icône dans la zone de notification (tray) — fermer la fenêtre principale l'y envoie au lieu de quitter. Clic gauche sur l'icône pour la faire revenir ; clic droit pour un menu avec tes 5 jeux les plus récemment joués (lance directement, comme **Jouer**), **Paramètres**, et **Quitter Ports Launcher**. Un bouton minimiser dédié vit aussi dans la barre de titre, juste à côté de ◯ Réglages

## Clavier et manette

| Touche ⌨️ | Bouton 🎮 | Action |
|---|---|---|
| Taper | — | Filtre le catalogue en direct (recherche floue) |
| `↑` / `↓` ou `Ctrl+W` / `Ctrl+S` | Croix directionnelle / stick gauche | Déplace la sélection haut / bas |
| `←` / `→` ou `Ctrl+A` / `Ctrl+D` | Croix directionnelle / stick gauche | Saute d'une page (10 lignes, liste fenêtrée) / d'une colonne (grille Bibliothèque) |
| `Entrée` | `A` ou `Start` | Installe le port sélectionné s'il n'est pas encore installé, le lance sinon |
| `Shift+Entrée` | — | Ouvre le dossier d'installation du port sélectionné dans l'Explorateur |
| — | `X` | Ouvre le panneau Info du port sélectionné |
| — | `Y` | Ouvre ◯ Réglages |
| `Alt+Entrée` | `Back` | Bascule le mode Bibliothèque plein écran |
| `Ctrl+1`...`Ctrl+9` / `Ctrl+0` | — | Redimensionne le lanceur fenêtré à 10%...90% / 100% de la taille de l'écran, mode fenêtré uniquement |
| `Ctrl+-` / `Ctrl+=` | — | Réduit / agrandit la bordure de 1px, mode fenêtré uniquement |
| `Échap` | `B` | Ferme le dialogue au premier plan s'il y en a un, sort du mode Bibliothèque s'il est actif, sinon ferme le lanceur (`B` seul ne fait que sortir d'un dialogue) |

Branche une manette XInput (façon Xbox) et elle répond immédiatement, sans configuration, juste à côté du clavier. La barre de recherche garde toujours le focus dans la fenêtre principale — chaque touche/bouton ci-dessus y est intercepté directement. Un dialogue ouvert par-dessus (Info, ◯ Réglages, progression d'install, sélecteur de fichier/exécutable...) a son propre focus : les mêmes touches/boutons y déplacent la sélection, `Entrée`/`A` l'active, `Échap`/`B` le ferme (sauf le dialogue de progression d'install, qui ne peut pas être interrompu). Déplacer la sélection à la souris et au clavier/à la manette reste toujours synchronisé — une seule chose est jamais mise en surbrillance à la fois, peu importe comment tu l'y as amenée.

Il est aussi possible de filtrer la recherche par tag pour trouver des jeux. Quelques-uns à connaître : `free` pour les jeux **légalement** gratuits (open-source ou freeware), `quality` pour les ports jugés particulièrement soignés/bien faits, et `online` pour les ports avec multijoueur en ligne. Le reste des tags du catalogue fonctionne pareil — plateforme d'origine (`n64`, `ps1`, `snes`, `360`, `gc`...), genre (`platformer`, `rpg`, `fighting`...), `multiplayer`, `multilingual`, etc.

Deux mots-clés, tapés seuls, font passer une partie de la liste en tête : `install` (ou `installé`) montre d'abord tes ports installés, et `récent` tes 5 derniers jeux joués, les mêmes que dans le menu du tray. Les ports dont le nom contient le mot suivent quand même. Ils marchent en anglais (`installed`, `recent`) et dans la langue de l'interface, accents facultatifs.

## Mode Bibliothèque

`Alt+Entrée` bascule vers une grille plein écran de tous les ports actuellement *installés* — comme la bibliothèque Big Picture de Steam. Les ports pas encore installés n'apparaissent que dans la vue liste fenêtrée, jamais en mode Bibliothèque. `Échap` (ou `Alt+Entrée` à nouveau) revient à la vue fenêtrée.

## Panneau Info

Sélectionne un port et ouvre son panneau **Info** (bouton, ou `X` à la manette) pour sa version/tag installée, les instructions d'installation éventuelles (texte sélectionnable, copiable/collable), et des liens en un clic vers son site, sa page de mods, son dossier d'installation et son dossier de sauvegarde — plus un bouton **Dossier de sauvegarde 2** pour les ports avec un second emplacement de sauvegarde indépendant (`save2`). N'importe lequel de ces boutons est simplement désactivé s'il n'existe pas encore (pas installé, le jeu n'a pas encore créé de sauvegarde, ou le port n'a tout simplement pas de second emplacement). `↑`/`↓` (ou la croix directionnelle/le stick de la manette) fait défiler le texte d'instructions quand il est trop long pour tenir ; `←`/`→` déplace la sélection entre les boutons, `Entrée`/`A` active celui qui est en surbrillance.

À côté du texte de version, un bouton **Sélectionner une version** (ports GitHub/GitLab/Forgejo uniquement) récupère les dernières releases disponibles et permet d'en installer une autre que la dernière — pratique quand la version la plus récente n'a pas de build pour ta plateforme, ou pour simplement revenir en arrière. Il va toujours chercher les infos fraîches sur GitHub/GitLab/Forgejo, donc choisir la plus récente dans la liste permet aussi de forcer une mise à jour immédiatement ; installer une version précise de cette façon désactive aussi l'auto-MAJ pour ce port, pour ne pas se la faire silencieusement remplacer par la dernière release au prochain **Jouer**.

Pour un port installé, la ligne affiche aussi **Mise à jour : activée/désactivée**, **Exécutable favori**, la dernière partie et le temps de jeu, chacun avec son propre bouton juste sous le texte de version/statut — active ou désactive l'auto-MAJ port par port, choisis quel exécutable **Jouer** lance directement sans redemander à chaque fois, ou réinitialise le temps de jeu suivi pour ce port. Un port dont l'auto-MAJ est désactivée affiche un bouton **Mettre à jour** jaune barré à côté de **Jouer** dans la liste principale, comme rappel qu'il ne se mettra pas à jour tout seul.

À côté, un bouton **Installer les extras** installe des pré-configurations optionnelles pour le port quand elles sont disponibles, en écrasant celles déjà en place — jamais récupérées automatiquement par **Jouer**/**Installer**, toujours à activer explicitement depuis ici.

## Sauvegardes de jeux

Ports Launcher gère deux mécanismes de sauvegarde séparés, tous deux basés sur les champs `save`/`save2` de `catalog.json`, rangés dans un dossier `Saves Backup` à côté de l'exécutable :

**Préservation automatique** (désinstallation/réinstallation) — désinstaller un port dont la sauvegarde vit dans le dossier d'installation la copie vers `Saves Backup/Pending Restore/<folder>/save_folder/` (ou `.../save_folder2/` pour le second champ) juste avant que le reste du dossier ne soit supprimé, puis une installation ultérieure de ce même port la remet directement en place et supprime cette copie temporaire. Une sauvegarde qui vit ailleurs (ex: sous `%APPDATA%`) n'est de toute façon jamais touchée par une désinstallation, elle y survit déjà d'elle-même. `Pending Restore` n'est jamais un historique : un seul emplacement par port/champ, écrasé à chaque désinstallation — utile à savoir si tu fouilles `Saves Backup/` à la main pour une sauvegarde qui semble avoir disparu en pleine réinstallation, ou si une installation est interrompue et qu'il faut la récupérer manuellement.

**Export manuel** (bouton **Copie de sauvegardes**, voir ◯ [Réglages](#réglages) juste en dessous) — à la demande, exporte les sauvegardes de tout le catalogue (installé ou non, externe ou locale) dans `Saves Backup/Global Backups/<date>.zip`. Relancer le même jour écrase le `.zip` du jour avec l'état actuel plutôt que de fusionner dedans, pour qu'un port désinstallé depuis ne traîne pas dedans -- chaque date reste un instantané propre, un vrai historique contrairement à `Pending Restore`.

## Réglages

Ouvre-le depuis le bouton **◯** de la barre de titre (ou `Y` à la manette). Les réglages sont rangés en cinq catégories : **Apparence**, **Bibliothèque**, **Discord**, **Launcher** et **Alimentation**. Choisir une catégorie l'ouvre sur place ; `Échap`, `B` ou `Retour arrière` sur une recherche vide remonte d'un niveau. Taper du texte cherche dans tous les réglages d'un coup, catégories comprises, et affiche où se trouve chaque résultat (`Bibliothèque → Fichiers → state.json`). Les interrupteurs (activé/désactivé) et les choix (un thème, une langue) s'appliquent directement dans le menu, qui reste ouvert ; le reste le ferme puis agit, sauf **Synchroniser maintenant** (voir **Catalogues** plus bas).

**Apparence**

- **Thèmes** et **Langue** listent tous les thèmes et toutes les langues directement dans le menu, en commençant sur celui en cours, et la recherche des réglages les trouve aussi. Pour Thèmes, déplacer la sélection (survol souris, ou `↑`/`↓`/le stick de la manette) prévisualise instantanément sur toute l'appli ; en choisir un l'enregistre dans `state.json`, et revenir en arrière sans choisir (`Échap`) remet le thème enregistré. Langue change la langue de l'interface immédiatement à la sélection, menu compris, sans redémarrage. Dans les deux cas, le menu reste ouvert pour en essayer un autre.
- **Accélération matérielle** est désactivée par défaut — le processeur dessine la fenêtre, léger même sur les PC modestes et ceux sans pilote OpenGL, sans les animations d'allumage et de plein écran. Activée, c'est la carte graphique, avec ses animations. Ports Launcher redémarre pour l'appliquer. Si la fenêtre ne peut s'ouvrir avec l'accélération, il la désactive et redémarre de lui-même.

**Bibliothèque**

- **Catalogues** liste les catalogues détectés, chacun avec un interrupteur activé/désactivé (`catalog.json` compris). La bibliothèque suit aussitôt ; un port d'un catalogue désactivé en disparaît, mais ses fichiers restent dans `Library/` et il revient installé quand le catalogue est réactivé. À côté de chaque catalogue, l'état de sa synchro : *vérifié il y a 2 h*, *échec : …* si la dernière vérification n'a pas abouti (la copie locale reste utilisée), *local* pour un catalogue qu'aucune adresse ne tient à jour, ou *synchro désactivée* quand les mises à jour des catalogues sont coupées dans `state.json`. **Synchroniser maintenant**, en bas de la liste, vérifie tous les catalogues tout de suite au lieu d'attendre la prochaine vérification périodique (toutes les 12 heures) ; le menu reste ouvert pour suivre les états, et la bibliothèque suit sans redémarrage.
- **Fichiers** ouvre le dossier de Ports Launcher ou le dossier `Library` dans l'Explorateur, ou `state.json` dans ton éditeur par défaut. Le launcher continue d'écrire dans `state.json` tant qu'il tourne : enregistre tes modifications, puis utilise aussitôt **Launcher → Redémarrer** pour qu'elles soient lues.
- **Outils** liste des outils externes pratiques pour préparer les fichiers demandés par les ports (archiveurs, patcheurs, extracteurs de disques, convertisseurs...) dans une liste à part, cherchable par nom ou par tag (`patcher`, `psp`, `360`...) ; `Échap` ou `B` ramène à **Bibliothèque**. En choisir un ouvre sa page dans le navigateur — tu le télécharges et l'installes toi-même. La liste vient de la section `"tools"` de `catalog.json`, elle suit donc les mises à jour du catalogue, et s'y ajoutent les outils de tes propres catalogues.
- **Copie de sauvegardes** demande confirmation, puis exporte les sauvegardes de tout le catalogue vers un `.zip` daté (voir [Sauvegardes de jeux](#sauvegardes-de-jeux) plus haut), avec une fenêtre de progression pendant la copie.

**Discord**

- **Discord Rich Presence** est désactivé par défaut — affiche le jeu auquel tu joues sur ton statut Discord tant qu'il tourne, et s'efface dès sa fermeture.
- **Custom Rich Presence** est désactivé par défaut — affiche ton propre statut à la place, tant que Ports Launcher tourne, avec le temps écoulé et le bouton **Ports Launcher** ; les jeux n'affichent plus leur propre présence tant qu'il est activé. Son texte et son icône se règlent dans `state.json` (voir **Fichiers** plus haut) :

  ```json
  "custom_presence": {
    "enabled": true,
    "text": "Ton texte",
    "icon": "https://... (adresse d'image publique, facultative)"
  }
  ```

  Sans `text`, il ne fait rien et les jeux gardent leur présence habituelle. **Discord Rich Presence** doit aussi être activé.

**Launcher**

- **Vérifier les mises à jour** coupe toutes les vérifications de mise à jour d'un coup (celles du launcher ET de chaque port installé au moment du **Jouer**), pour qui préfère tout mettre à jour à la main.
- **Forcer la mise à jour** relance l'updater du launcher tout de suite, sans vérifier au préalable qu'une nouvelle version existe réellement — pour qui ne veut pas attendre la vérification périodique (ou l'a désactivée juste au-dessus).
- **Annonces** est activé par défaut — affiche les messages du mainteneur dans un bandeau à gauche des boutons du pied de page, en mode fenêtré uniquement. Le texte défile seulement s'il ne tient pas dans le bandeau, et si le message a un lien, cliquer sur le bandeau l'ouvre dans le navigateur. Désactivé, Ports Launcher ne va plus du tout les chercher.
- **Lancer au démarrage** est désactivé par défaut — ouvre Ports Launcher à l'ouverture de ta session. Si tu déplaces son dossier, lance-le une fois depuis le nouvel emplacement et le démarrage suit.
- **Redémarrer** ferme Ports Launcher et le rouvre.
- **Quitter Ports Launcher** le ferme pour de bon, comme l'entrée du menu du tray, hors d'atteinte à la manette.
- **Version** affiche la version du launcher et ouvre la page du projet.

**Alimentation**

- **Éteindre** et **Redémarrer** éteignent ou redémarrent l'ordinateur tout de suite, pratique à la manette quand tu joues sur une TV. `Échap` ou `B` revient en arrière sans rien faire.

## Configuration

### `catalog.json`

Le catalogue principal. Pas fait pour être édité à la main : il est remplacé en bloc à chaque mise à jour du catalogue, donc tout ce que tu y ajoutes toi-même se fait silencieusement écraser au prochain rafraîchissement — mets plutôt tes propres ports dans un autre catalogue (voir plus bas).

### Tes propres catalogues

Tout fichier `.json` à côté de Ports Launcher dont le nom contient `catalog` (`catalog.local.json`, `mon-catalog.json`...) est aussi un catalogue. Il suit exactement le format de `catalog.json` — une liste `"ports"` et une liste `"tools"` — et tout est fusionné en une seule bibliothèque et une seule liste d'Outils. Par défaut, seul `catalog.json` est téléchargé, plus les catalogues que tu ajoutes à `"catalog_urls"` (voir [`state.json`](#statejson)) : tes propres catalogues survivent donc à toutes les mises à jour du catalogue.

- **Ordre :** `catalog.json` d'abord, puis les autres catalogues par ordre alphabétique, 10 fichiers au plus. Une entrée remplace celle de même `folder` (ports) ou de même `name` (outils) lue avant elle : un de tes ports avec le même `folder` qu'un port officiel le remplace donc.
- **Ports sans `source` :** pour les jeux que tu installes toi-même — Installer crée le dossier sous `Library/`, tu y places les fichiers du jeu, et il se lance comme n'importe quel autre port.
- **Fichier illisible :** ignoré, le reste se charge quand même.
- **Catalogues externes :** ajoute leurs URL à `"catalog_urls"` dans `state.json` (voir plus bas) : chacun est téléchargé à côté de Ports Launcher et tenu à jour. Tu peux aussi en enregistrer un toi-même au même endroit (tout nom contenant `catalog`), mais il n'est alors pas mis à jour. Certains catalogues externes ont leur propre format, reconnu à son contenu : ceux-là ne font qu'*ajouter* des jeux — un projet déjà présent dans tes autres catalogues est ignoré, tes autres catalogues ont donc toujours la priorité — et seuls les projets publiés pour ton système sont listés.
- **Désactivé dans Réglages → Bibliothèque → Catalogues :** pas lu du tout. Les catalogues désactivés sont listés sous `"disabled_catalogs"` dans `state.json` ; un catalogue nouvellement ajouté est activé.
- **Jeux Steam :** une `source` comme `https://store.steampowered.com/app/620/` est un jeu Steam ; `folder` n'est pas nécessaire. Les jeux installés sont détectés sur tous les disques, que Steam soit ouvert ou non. **Installer** ouvre sa page dans Steam, **Jouer** le lance par Steam, et **Désinstaller** passe la main à Steam. Les extras et les dossiers de sauvegarde marchent comme d'habitude ; les versions, les mises à jour, le temps de jeu et la présence Discord sont laissés à Steam.
- **`source_type` :** comment lire `source`. Sans lui, un lien de dépôt `github.com`, `gitlab.com` ou `codeberg.org` est reconnu comme tel, et tout autre lien est un téléchargement direct. `"forgejo"` lit `source` comme un dépôt sur n'importe quelle instance Forgejo (`https://hôte/owner/repo`), et `"direct"` force un téléchargement direct. Une valeur inconnue fait ignorer l'entrée par Ports Launcher.

Ports Launcher crée `catalog.local.json` comme exemple s'il n'existe pas encore, avec un port et un outil désactivés (`"-name"` au lieu de `"name"`, ce qui fait que Ports Launcher les ignore) — renomme `"-name"` en `"name"`, remplis de vraies valeurs, et ça devient une vraie entrée. Un `ports.local.json` existant, venant d'une ancienne version, est renommé automatiquement.

### Sur Android

Réglages → Catalogues fonctionne de la même façon, à quelques différences près :

- **Dossier des catalogues :** choisis un dossier de ton appareil ; ses `.json` dont le nom contient `catalog` sont lus. Une entrée remplace celle de même `name`. Les catalogues externes à leur propre format ne sont pas pris en charge.
- **Gérer les applis installées :** coche tes applis installées pour les ajouter à `catalog.local.json`, décoche-en une pour la désactiver, fais un appui long dessus (ou **Y** à la manette) pour la supprimer. Les entrées que tu écris à la main dans ce fichier ne sont jamais modifiées, tant qu'elles ne contiennent pas `"android_managed"`.
- **Exporter / Importer la configuration** (Réglages) enregistre tes réglages et tes temps de jeu dans un fichier, pour les restaurer sur un nouveau téléphone par exemple. Les catalogues n'en font pas partie : ce sont déjà des fichiers de ton dossier.
- **État de la synchro et Synchroniser maintenant :** seul `catalog.json` est téléchargé, les catalogues de ton dossier affichent donc *local*. Les mots-clés de recherche `install` et `récent` marchent aussi, `récent` correspondant aux raccourcis de l'icône de l'appli.

### `state.json`

Le fichier de configuration de Ports Launcher — versions installées/temps de jeu, état de la fenêtre, préférences d'affichage, et horodatages des vérifications de mise à jour, écrit automatiquement au fil de l'utilisation.

Tu peux aussi y ajouter une clé `"github_token"`/`"gitlab_token"` à la main pour augmenter le quota d'API GitHub/GitLab pour les vérifications de mise à jour. Pour Forgejo, chaque instance a ses propres tokens : remplis `"forgejo_tokens"` avec un token par hôte, comme `{"codeberg.org": "..."}` — un token n'est jamais envoyé qu'à son propre hôte. Ce token est alors stocké en **texte clair** — ne partage jamais ce fichier, ne l'upload nulle part, et ne le laisse jamais visible sur un stream/partage d'écran.

Pour récupérer le catalogue, les thèmes ou les annonces depuis une autre adresse, remplis la clé `"catalog_urls"`, `"themes_url"` ou `"announcement_url"` (Ports Launcher fermé, sinon ta modification est écrasée). Ce doivent être des liens `https://`. Laissées vides, Ports Launcher utilise ses adresses par défaut. `"catalog_urls"` est la liste des catalogues à suivre en plus de celui par défaut, qui est toujours téléchargé : `"catalog_urls": ["https://example.com/catalog.json", "https://example.org/games.json"]`. Chaque adresse a son propre fichier (`catalog.json` pour le catalogue par défaut, un nom tiré de l'adresse pour les autres) et se met à jour séparément. Retirer une adresse laisse son fichier en place : supprime-le, ou désactive-le dans Réglages → Bibliothèque → Catalogues.

Pour garder tes ports ailleurs (un autre disque, la carte microSD d'un Steam Deck), remplis `"library_dir"` avec un dossier, Ports Launcher fermé : `"library_dir": "D:\\Jeux\\Ports"` (antislashs doublés, ou `/` à la place), ou un chemin relatif au dossier de Ports Launcher. Les ports s'installent directement dans ce dossier, créé s'il manque mais que son parent existe. Choisis un dossier réservé à Ports Launcher : un sous-dossier qui porte le nom d'une entrée du catalogue compte comme ce port installé, et désinstaller le port le supprime. Les ports déjà installés ne sont pas déplacés : déplace-les toi-même, ils sont retrouvés par nom de dossier. Laissé vide, ou si le dossier est inutilisable au démarrage (disque débranché…), Ports Launcher utilise le dossier `Library` à côté de lui, et le signale dans le second cas.

## Crédits

- [SteamGridDB](https://www.steamgriddb.com/) pour les visuels de boîte utilisés par les entrées du catalogue
- Les créateurs des recomps/source-ports catalogués dans `catalog.json` — sans leur travail, souvent des mois de rétro-ingénierie bénévole, rien de tout ça n'existerait
- [7-Zip](https://github.com/ip7z/7zip), dont une version minimale en ligne de commande est fournie avec Ports Launcher pour extraire les releases des ports
- [Slint](https://slint.dev), pour l'interface

<a href="https://slint.dev"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light-large.png" alt="Made with Slint" width="140"></a>

## Licence

Gratuit pour un usage personnel et non commercial. Copyright (C) 2026 Nyaldee, tous droits réservés — les conditions complètes sont dans [LICENSE](LICENSE) (en anglais). À télécharger uniquement depuis [ports-launcher.nyaruhodo.com](https://ports-launcher.nyaruhodo.com/).

[Claude](https://claude.com), l'IA d'Anthropic, a contribué au code de ce projet.
