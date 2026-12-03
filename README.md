# École de Rugby — Espace éducateurs

Plateforme en ligne pour les éducateurs de l'école de rugby (Baby à M14) et le Bureau :
planification annuelle, création de séances avec schémas, bibliothèque, documents officiels,
formation interne, entretiens et organisation du Tournoi Savoirin.

- **Site** : fichiers statiques (`index.html`, `config.js`, `supabase.js`), hébergés gratuitement sur GitHub Pages.
- **Données partagées et comptes** : Supabase (offre gratuite).

## Rôles

| Rôle | Accès |
|---|---|
| **Bureau** | Tout : formation interne, entretiens, pointage, documents officiels, tournoi, gestion des comptes |
| **Éducateur** | Planification, séances, bibliothèque ; lecture des documents officiels et de la formation |
| **En attente** | Aucun accès tant que le Bureau n'a pas validé le compte |

Le **premier compte créé** devient automatiquement « Bureau ». Les éducateurs créent ensuite leur
compte depuis la page de connexion, et le Bureau valide leur accès dans **Bureau → 👥 Comptes**.

## Installation (une seule fois)

### 1. Base de données Supabase
1. Créer un compte sur https://supabase.com puis **New project** (région : Europe, ex. Paris ou Francfort).
2. Menu **SQL Editor → New query** : coller le contenu de `supabase/schema.sql`, puis **Run**.
3. Menu **Project Settings → API** : noter la **Project URL** et la clé **anon / publishable**.
4. Menu **Authentication → URL Configuration** : mettre l'adresse du site
   (ex. `https://VOTRE-NOM.github.io/edr-oyonnax/`) dans **Site URL** et dans **Redirect URLs**.

### 2. Configuration du site
Renseigner `config.js` avec l'URL et la clé anon du projet. Cette clé est publique par nature :
la sécurité est assurée par les règles d'accès de la base (voir `supabase/schema.sql`).

### 3. Mise en ligne (GitHub Pages)
Dans le dépôt GitHub : **Settings → Pages → Deploy from a branch → `main` / root → Save**.
Le site est disponible quelques minutes plus tard à `https://VOTRE-NOM.github.io/NOM-DU-DEPOT/`.

### 4. Premier accès
Ouvrir le site, **Créer un compte** (ce sera le compte Bureau), confirmer l'e-mail, se connecter.
Envoyer ensuite l'adresse du site aux éducateurs.

## Bon à savoir
- Les fichiers déposés (documents, vidéos) sont limités à 50 Mo chacun ; pour les vidéos, préférez un lien YouTube/Vimeo.
- Bureau → bouton **⬇ Sauvegarde** (en bas à gauche) : télécharge une copie complète des données. À faire régulièrement.
- Supabase gratuit met le projet en pause après 7 jours sans aucune visite ; il se réactive depuis le tableau de bord Supabase.
- L'envoi d'e-mails intégré de Supabase est limité (quelques e-mails par heure) : suffisant pour un club,
  sinon configurer un fournisseur SMTP dans **Authentication → Emails**.
