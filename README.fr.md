# Claude PM Skills

*[English version](README.md)*

Des skills qui font faire à Claude du travail de chef de projet et de product
manager : auditer une idée avant que quiconque la construise, transformer un
transcript en backlog, tenir la checklist d'un projet, rédiger un compte rendu
sur lequel on agit vraiment.

Elles viennent d'une pratique réelle, donc elles ont des opinions. C'est le
but : une skill qui refuse de prendre position produit du texte que personne
ne lit.

🔴 **Elles sont écrites pour fonctionner chez n'importe qui.** Quand une skill
a besoin de connaître votre organisation, votre produit ou votre client, elle
vous le demande au moment où elle se déclenche. Aucune ne transporte le
contexte de quelqu'un d'autre, aucune ne présuppose votre secteur.

## Les skills

| Skill | Ce qu'elle fait | Se déclenche sur |
|---|---|---|
| **[`product-idea-audit`](skills/product-idea-audit/)** | Confronte une idée produit au marché réel, puis l'élargit. Sept angles auxquels l'idée doit survivre, six mouvements créatifs, et un verdict qui a le droit d'être « on arrête » | *« est-ce une bonne idée »*, *« est-ce qu'on construit ça »*, *« démonte-moi cette idée »*, comparer plusieurs idées avant de trancher |
| **[`backlog-scanner`](skills/backlog-scanner/)** | Transforme un transcript en candidats de backlog rédigés en user stories, et oriente vers leur vraie destination tout ce qui est en réalité un bug, une tâche ou un document | *« scan du backlog »*, *« extrais les items »*, la remise d'un compte rendu de réunion |
| **[`weekly-watch`](skills/weekly-watch/)** | Produit une veille hebdomadaire où chaque item est vérifié sur une source primaire et dit ce qu'il change pour la feuille de route du lecteur | *« lance la veille »*, *« que s'est-il passé cette semaine sur X »*, une veille récurrente |
| **[`action-tracker`](skills/action-tracker/)** | Extrait d'une conversation tout ce que l'utilisateur s'est engagé à faire, y compris ce qu'il a promis dans un document qu'il a écrit, et marque en rouge chaque champ que personne n'a énoncé au lieu de le deviner | *« mes actions »*, *« qu'est-ce que je me suis engagé à faire »*, *« ma todo de ce chat »* |
| **[`meeting-minutes`](skills/meeting-minutes/)** | Transforme un transcript en compte rendu qui tient devant ceux qui étaient dans la salle : les décisions séparées des actions qui les exécutent, les limites acceptées tenues hors du tableau des risques, et une passe qui rattrape le nom de produit que personne n'a prononcé | *« rédige ce compte rendu »*, *« minutes »*, la remise d'un transcript |

## Installer une skill

**Claude Code**, pour vous, partout :

```bash
git clone https://github.com/romain-nicod/claude-pm-skills.git
cp -R claude-pm-skills/skills/product-idea-audit ~/.claude/skills/
```

**Claude Code**, pour un dépôt, afin que tous ceux qui y travaillent aient la
même skill sans rien installer :

```bash
cp -R claude-pm-skills/skills/product-idea-audit .claude/skills/
```

**claude.ai** : compressez le dossier de la skill et déposez-le dans les
Paramètres, section Capacités.

Une skill ne s'exécute que depuis un dossier `skills/` que Claude lit. Copier
le `SKILL.md` seul laisse son dossier `references/` derrière, et la skill
tournera silencieusement à moitié de sa puissance.

## Ce que contient une skill

`SKILL.md` porte la méthode et l'en-tête qui dit à Claude quand se déclencher.
`references/` porte ce dont la méthode a besoin sans qu'il soit utile de le
charger à chaque exécution : les jeux de questions complets, les gabarits de
briefing, le détail. Claude va les lire quand le déroulé le lui dit.

## Licence

[CC BY-SA 4.0](LICENSE). Réutilisez, adaptez, vendez ce que vous en tirez, et
partagez ce que vous adaptez aux mêmes conditions. Gardez le crédit visible,
comme l'explique [`NOTICE`](NOTICE). Les versions antérieures gardent la
licence sous laquelle elles ont été publiées ; `NOTICE` dit lesquelles.
