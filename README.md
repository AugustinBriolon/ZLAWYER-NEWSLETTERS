# zLawyer newsletters

Source repo for zLawyer newsletters: **email (MJML)** + **website copy (Markdown)** kept in sync.

## Layout

```text
01-<slug>/
  <slug>.mjml   # email
  <slug>.md     # website (frontmatter + body)
02-<slug>/
  …
assets/
AGENTS.md       # rules for humans and coding agents
```

Folders are numbered (`01`, `02`, …) by publication date (oldest first). The public slug is the part **after** the number.

## Rules

See **[AGENTS.md](./AGENTS.md)**:

- Every newsletter has both `.mjml` and `.md`
- Updating one format requires updating the other in the same change

## Envoyer une newsletter avec Mailjet

Deux méthodes : donner directement le MJML à Mailjet (le plus simple), ou compiler soi-même en HTML.

### Méthode recommandée — importer le MJML dans Mailjet

Mailjet compile le MJML lui-même :

1. Dans Mailjet : **Mes templates marketing** → **Créer un nouveau template** → **En le codant en MJML**.
2. Au choix :
   - **Importer depuis un fichier** : télécharger le `.mjml` depuis GitHub (bouton **Download raw file**) et l'importer ;
   - **Coder de zéro** : ouvrir le `.mjml` sur GitHub, cliquer sur **Raw**, tout copier, puis remplacer tout le contenu de l'éditeur MJML de Mailjet par ce code.
3. Vérifier l'aperçu, enregistrer, puis utiliser ce template pour la campagne.
4. Passer à **Vérifier avant l'envoi** ci-dessous.

Si un rendu diffère de l'aperçu attendu (Mailjet peut utiliser une version de MJML différente), utiliser la méthode HTML ci-dessous.

### Méthode alternative — compiler en HTML

#### 1. Compiler le MJML en HTML

**Option A — en ligne (rien à installer)**

1. Ouvrir le fichier `.mjml` de la newsletter sur GitHub (ex. `14-tout-est-inclus/tout-est-inclus.mjml`), cliquer sur **Raw**, tout sélectionner et copier.
2. Aller sur <https://mjml.io/try-it-live>, effacer le contenu de gauche et coller le MJML.
3. Cliquer sur **View HTML** (en haut à droite) puis copier tout le HTML.

**Option B — en ligne de commande (Node.js installé)**

```bash
npx mjml 14-tout-est-inclus/tout-est-inclus.mjml -o tout-est-inclus.html
```

Puis ouvrir `tout-est-inclus.html` et copier tout son contenu. Ne pas committer ce fichier HTML : la source reste le `.mjml`.

#### 2. Coller le HTML dans Mailjet

1. Créer la campagne et choisir de coder son propre template en **HTML**.
2. Coller le HTML compilé dans l'éditeur de code et enregistrer.

### Vérifier avant l'envoi (les deux méthodes)

- **Objet de l'email** : reprendre le `mj-title` du MJML (= `title` du `.md`). Le texte de pré-en-tête est déjà dans le code (`mj-preview`).
- **Images** : elles doivent être hébergées en ligne. Les images du dossier `assets/` sont servies directement depuis GitHub (dépôt public) :
  `https://raw.githubusercontent.com/AugustinBriolon/ZLAWYER-NEWSLETTERS/main/assets/<fichier>`
  Une image n'est disponible qu'une fois poussée sur `main`. Ne pas renommer ni supprimer une image déjà envoyée, et garder le dépôt public, sinon elle disparaît des emails reçus.
- **Désinscription** : le lien `[[UNSUB_LINK_FR_FR]]` est une variable Mailjet, à laisser telle quelle.
- **Test** : s'envoyer un email de test et l'ouvrir dans **Outlook PC**, Gmail et sur mobile.

## Website frontmatter example

```yaml
---
title: "…"
date: "YYYY-MM-DD"
description: "…"
slug: "my-newsletter"
---
```
