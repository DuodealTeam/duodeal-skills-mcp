# Duodeal — skills pour Claude

Ce dépôt fournit **8 skills** qui donnent à Claude le savoir-faire Duodeal : embarquer un
nouveau compte, créer un devis, le rendre **design** (qualité selling page), **transposer
le deck d'un designer** (PDF ou `.ai`) en blocs, manipuler les **blocs V2**, **récupérer
des données du client** depuis un bloc html, et se repérer dans l'API.

> **Ce dépôt ne contient que les skills** (le savoir-faire). Les **outils** Duodeal
> (créer un deal, un devis, des lignes, des blocs…) sont fournis séparément par le
> **connecteur MCP officiel Duodeal** (OAuth). Les skills guident Claude pour bien
> l'utiliser.

## Installation

Le plus simple, sans rien taper dans un terminal : ouvre Claude Code dans le dossier de
ton projet et colle **cette phrase** :

```
Installe les skills Duodeal dans ce projet, en suivant la procédure décrite sur
https://github.com/DuodealTeam/duodeal-skills-mcp/blob/main/install/PROCEDURE.md
```

<details>
<summary>English version of the same sentence</summary>

```
Install the Duodeal skills in this project, following the procedure at
https://github.com/DuodealTeam/duodeal-skills-mcp/blob/main/install/PROCEDURE.md
```

</details>

Puis redémarre Claude Code pour que les skills soient chargées.

Toute la procédure vit dans **[install/PROCEDURE.md](install/PROCEDURE.md)** — un seul
endroit, que Claude lit au moment de l'installation. Elle sert aussi bien à installer qu'à
mettre à jour : la même phrase, en remplaçant « Installe » par « Mets à jour », refait le
travail proprement.

L'avantage sur un long prompt copié-collé : la procédure peut être corrigée sans que
personne n'ait à rediffuser le bon texte. Ce qui a déjà servi — le prompt qui circulait
n'installait pas la mise à jour automatique.

### En ligne de commande

```bash
claude plugin marketplace add DuodealTeam/duodeal-skills-mcp
```

```bash
claude plugin install duodeal@duodeal-marketplace
```

Mise à jour : `claude plugin marketplace update duodeal-marketplace` **puis**
`claude plugin update duodeal@duodeal-marketplace` (la première rafraîchit le catalogue, la
seconde remplace la version installée ; redémarrer Claude pour l'appliquer).

> ℹ️ Dépôt **public** : aucun accès GitHub particulier n'est nécessaire.

## Rester à jour

⚠️ **Le client installé par le prompt n'a pas de dépôt git** : le prompt clone dans un
dossier temporaire puis le supprime. Il n'y a donc **rien à `git pull`** de son côté —
rafraîchir, c'est **refaire la copie**. Laissée seule, une installation reste figée à la
version du jour où elle a été faite.

La mise à jour est donc assurée par **deux couches**, et la seconde existe parce que la
première peut échouer.

**1. Automatique** — le prompt d'installation pose `install/duodeal-skills-update.sh` dans
`.claude/` et **deux** hooks qui l'exécutent : `SessionStart` **et** `UserPromptSubmit`.
Le second n'est pas une redondance : `SessionStart` ne se déclenche qu'au démarrage, donc
une session gardée ouverte plusieurs semaines ne serait jamais rafraîchie. `UserPromptSubmit`
se déclenche à chaque message — et comme le script sort en 15 ms quand les skills sont
fraîches, ça ne coûte rien. Quand un rafraîchissement échoue, l'alerte est limitée à **une
fois par jour** pour ne pas harceler à chaque message. Au-delà de **7 jours** il re-télécharge
les skills, réécrit la date (donc le compteur repart : c'est **récurrent**, pas un
déclenchement unique) et affiche une ligne. En deçà de 7 jours il ne dit rien et coûte
~15 ms. Il ne supprime que les dossiers `duodeal-*` : les skills du client ne sont jamais
touchées, et rien n'est effacé avant que le remplacement ne soit vérifié.

**2. Le warning** — si le rafraîchissement échoue (pas de réseau, pas de `git`, dossier
protégé), le hook **le dit au lieu de rester muet** :

> ⚠️ Vos skills Duodeal datent du 2026-08-26 (16 jours) et n'ont PAS pu être mises à jour :
> le téléchargement a échoué (réseau ?). Demandez à Claude « mets à jour mes skills Duodeal ».

Il n'avance alors pas la date, donc l'alerte revient à chaque session. Et il sort toujours
en code 0 : une mise à jour ratée ne casse jamais la session du client. En parallèle, chaque
skill vérifie elle-même la ligne `Skills Duodeal : mises à jour le <date>` de
`DUODEAL-CONTEXT.md` — ce qui couvre les clients installés avant ce mécanisme. La procédure
complète est dans
[`skills/duodeal-onboarding/references/updating-skills.md`](skills/duodeal-onboarding/references/updating-skills.md).

⚠️ **Les skills se chargent au démarrage de la session** : un rafraîchissement s'applique à
partir de la session **suivante**. Le message le dit.

## Les 8 skills

| Skill | Rôle |
| --- | --- |
| `duodeal-onboarding` | Premier lancement, en six étapes visibles et reprenables : connexion, questions de contexte (ou un devis déjà envoyé), paramétrage du compte, écriture du `DUODEAL-CONTEXT.md` et des règles du compte (Paramètres › IA), premier template (ou celui déjà livré sur le compte, lu et vérifié), première vraie proposition ; « vérifie mes modèles » à tout moment |
| `duodeal-mcp-best-practices` | Règles d'or et check-list de rendu : garder header + contacts natifs, blocs qui survivent à l'éditeur & au PDF, prix/devises, garde-fous d'écriture |
| `duodeal-quote-building` | Créer un devis de A à Z : client → deal → lignes → branding → CGV → les 2 liens à livrer |
| `duodeal-quote-design` | Devis **design** en HTML : design system, structure narrative, squelettes de blocs, reprise d'un devis existant, check-list de livraison (+ `references/`) |
| `duodeal-deck-to-blocks` | Un deal construit depuis un document du client (PowerPoint d'abord, puis `.ai`, Canva, PDF) avec inventaire et contrôle de toutes les images, et le deck d'un designer (PDF, `.ai`, export de slides) transposé en blocs V2 fidèles au pixel et lisibles sur mobile : lire les vraies valeurs dans le fichier, découper l'art, héberger la police de marque, boucle de calibration mesurée (+ `references/`) |
| `duodeal-v2-blocks` | Le système de blocs V2 des selling pages et sa manipulation sans risque |
| `duodeal-html-block-js` | L'API JavaScript `window.DuoDeal` d'un bloc html : lire le devis en direct, **récupérer et enregistrer les données du client** (formulaire, choix, pièces jointes), persistance par bloc, chiffrement des réponses (+ `references/`) |
| `duodeal-api-reference` | Référence de l'API Duodeal : opérations, conventions, filtres, erreurs connues, et carte de ce que le connecteur sait vraiment faire (+ `references/`) |

Ils s'enchaînent : *quote-building* (créer) → *quote-design* (mettre en forme) →
*v2-blocks* (écrire) → *mcp-best-practices* (vérifier avant de livrer). Quand le point de
départ est le fichier d'un designer, *deck-to-blocks* remplace *quote-design* : la mise en
page existe déjà et n'est pas à réinventer. Et dès qu'un bloc doit **lire le devis ou
collecter des données du client**, *html-block-js* s'ajoute à la chaîne.

Le `CLAUDE.md` du dépôt est à **copier à la racine du projet du client** pour rendre les
garde-fous permanents : un `CLAUDE.md` livré dans un plugin n'est pas chargé
automatiquement (un plugin ne charge que des skills). Le skill `duodeal-onboarding` porte
la règle d'entrée de toute façon et se déclenche seul.

## Les outils (connecteur MCP officiel)

Le savoir-faire de ces skills s'appuie sur les outils du **connecteur MCP officiel
Duodeal** (serveur distant, OAuth). Il s'ajoute dans Claude via **Personnaliser →
Connecteurs**. Une
fois le connecteur autorisé, ces skills disent à Claude comment l'utiliser
correctement.

Sans le connecteur, Claude a le savoir-faire mais aucune main sur le compte : c'est la
cause n°1 d'un premier essai qui ne produit rien.

## Ce qui n'est PAS dans ce paquet

Ce dépôt est **public** et installé par tous les clients Duodeal : il ne porte que ce qui
sert **le compte de chaque client**, c'est-à-dire les faits de la plateforme et les bonnes
pratiques générales. Les choix de style de Duodeal n'y figurent que comme **valeurs par
défaut**, que la marque du client ou sa préférence exprimée remplacent. Les détails propres
à un client, les outils internes et les références internes n'y ont pas leur place.

## Statut

Ce paquet est passé de « serveur MCP local + skills » à **skills seuls**, pour s'appuyer
sur le connecteur officiel OAuth (aucune clé à gérer côté client). Les mentions d'outils
dans les skills sont alignées sur les noms exacts du connecteur officiel. Un serveur MCP
local (à clé) reste disponible hors dépôt comme repli pour Claude Code en ligne de
commande.

Les skills couvrent **uniquement la V2** (éditeur à blocs, selling pages) ; l'ancien
rendu V1 (deal-views, customFields d'affichage) a été retiré.
