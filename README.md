# Portfolio — Nicolas AHADJITSE · Cybersecurity Student

Portfolio professionnel en **HTML / CSS / JavaScript pur** (aucune dépendance, aucun build).
Tout le code tient dans **un seul fichier `index.html`** (CSS et JS intégrés), ce qui évite les problèmes de liaison de fichiers.

---

## ▶️ Lancer le site

**Option 1 — double-clic** : ouvrez `index.html` dans Chrome, Edge ou Firefox.

**Option 2 — serveur local** (recommandé, se rapproche de la mise en ligne) :

```powershell
cd D:\Github\portofolio
python -m http.server 8080
```

Puis ouvrez <http://localhost:8080>.

> Les polices viennent de Google Fonts : hors connexion, le site utilise automatiquement les polices du système.

---

## 📁 Structure

```
portofolio/
├── index.html                      ← tout le site (HTML + CSS + JS)
├── README.md
└── assets/
    ├── certifications/             ← diplômes, certificats, attestations (PDF)
    │   └── thumbs/                 ← miniatures JPG affichées sur les cartes
    ├── projects/                   ← fiches PDF des projets (« Voir détails »)
    │   └── thumbs/                 ← miniatures (affichage mobile)
    ├── img/                        ← photo de profil (WebP + JPG) et image de partage og-image.jpg
    └── cv/                         ← CV téléchargeable
```

---

## ✏️ Configuration

En haut du `<script>` de `index.html`, l'objet `CONFIG` contient les liens personnels :

```js
const CONFIG = {
  email: 'ahadjitsenicolas@gmail.com',              // formulaire de contact + liens email
  github: '',                                       // à compléter : 'https://github.com/votre-pseudo'
  linkedin: '',                                     // à compléter : 'https://www.linkedin.com/in/votre-profil'
  linktree: 'https://linktr.ee/nicolasahadjitse',
  cv: 'assets/cv/CV_Nicolas_AHADJITSE.pdf',
  ...
};
```

Tant qu'un champ est vide, le lien correspondant est **masqué** (pas de lien cassé). Pour mettre à jour le CV, remplacez simplement `assets/cv/CV_Nicolas_AHADJITSE.pdf`.

Pour chaque projet (`PROJECTS`), renseignez `github` et `demo` quand ils existent ; sinon les boutons restent grisés.

---

## 🧩 Sections

| # | Section | Contenu |
|---|---------|---------|
| 1 | **Hero** | Nom, effet machine à écrire, fond de particules interactif, boutons CV / contact |
| 2 | **À propos** | Présentation, infos clés, intérêts : Network monitoring, Threat detection, Linux security |
| 3 | **Statistiques** | Compteurs animés **calculés automatiquement** à partir des données |
| 4 | **Compétences** | 3 groupes de barres de progression animées + nuage d'outils |
| 5 | **Projets** | 7 cartes filtrables · « Voir détails » ouvre la **fiche PDF** · icône ⬇ à droite de GitHub = **téléchargement du PDF** |
| 6 | **Parcours** | Timeline verticale animée (stages, formations, diplômes) |
| 7 | **Certifications** | 9 documents réels, filtrables, avec **aperçu PDF** et **téléchargement** |
| 8 | **Terminal** | Shell interactif (historique ↑↓, Tab, Ctrl+L, Ctrl+/) |
| 9 | **Contact** | Formulaire validé en temps réel (ouvre la messagerie, sans serveur) |
| 10 | **Footer** | Navigation, réseaux, copyright |

### Commandes du terminal

`help` · `whoami` · `skills` · `projects` · `open <n>` · `certs` · `experience` · `contact` · `ls` · `cat <fichier>` · `scan` · `theme` · `date` · `echo` · `history` · `sudo` · `clear`

---

## 🎨 Thèmes

| | Mode sombre (défaut) | Mode clair |
|---|---|---|
| Fond | Bleu nuit `#060913` | Crème `#fffaf4` |
| Primaire | Bleu `#4f8cff` | Orange `#ea580c` |
| Secondaire | Violet `#8b5cf6` | Rouge `#dc2626` |
| Accent | Cyan `#22d3ee` | Vert `#16a34a` |

Toutes les couleurs passent par des **variables CSS** (`:root` / `[data-theme="light"]`) : plus aucune couleur codée en dur, ce qui corrige le bug du mode clair illisible. Le choix est mémorisé.

---

## 🏅 Ajouter une certification

1. Copiez le PDF dans `assets/certifications/` (nom sans espaces ni accents, ex. `ccna-2027.pdf`).
2. Ajoutez une miniature `assets/certifications/thumbs/ccna-2027.jpg` (capture de la 1ʳᵉ page).
3. Ajoutez une entrée dans le tableau `CERTS` de `index.html` :

```js
{ file: 'ccna-2027', type: 'certification',   // certification | formation | stage | diplome
  title: 'CCNA', issuer: 'Cisco', date: 'Mars 2027', sort: '2027-03-15',
  desc: 'Description courte.' },
```

Le compteur, les filtres et le terminal se mettent à jour tout seuls.

---

## 🔒 Confidentialité

- Les documents de `assets/certifications/` sont des **copies** : les originaux de `D:\Docs` n'ont pas été modifiés.
- Sur les copies du **BAC** et du **BTS**, la **date et le lieu de naissance** (et le n° de table du BAC) ont été **masqués définitivement** avant publication.
- Le CV (`assets/cv/`) contient le **numéro de téléphone et l'email** : ils seront publics une fois le site en ligne.
- Les fiches de `assets/projects/` sont des **fiches de synthèse** : remplacez-les par vos vrais rapports en gardant le même nom de fichier.

---

## 🐛 Corrections apportées par rapport à la version précédente

- CSS et JS non chargés → **tout est intégré dans `index.html`**.
- Mode clair illisible (couleurs bleues codées en dur) → **thème 100 % variables CSS**, palette crème / orange / rouge / vert.
- « Voir détails » ouvrait un popup vide → ouvre maintenant la **fiche PDF** du projet ; l'icône ⬇ télécharge **le PDF propre à chaque projet**.
- Liens GitHub / LinkedIn / démo morts → **masqués ou désactivés** proprement tant qu'ils ne sont pas renseignés.
- Menu mobile cassé par le `backdrop-filter` de la navbar → flou déplacé sur un pseudo-élément.
- Statistiques figées → **calculées depuis les données**.
- Aperçu PDF illisible sur mobile → miniature + bouton « Ouvrir le PDF ».
- Accessibilité : navigation clavier, focus piégé dans les modales, `Échap`, lien d'évitement, `prefers-reduced-motion`.

---

## 🌐 Mise en ligne sur GitHub Pages

1. Créez un dépôt **public** nommé exactement **`nicksmart02.github.io`** (sans README).
   → le site sera servi à la racine : <https://nicksmart02.github.io/>
2. Envoyez le **contenu** du dossier `portofolio` (pas le dossier lui-même) : `index.html` doit être **à la racine** du dépôt.
3. *Settings › Pages* → **Source : Deploy from a branch** → branche **`main`**, dossier **`/ (root)`** → *Save*.
4. Attendez 1 à 3 minutes (onglet *Actions* → « pages build and deployment » doit être vert).

Depuis PowerShell :

```powershell
cd D:\Github\portofolio
git init -b main
git add .
git commit -m "Portfolio"
git remote add origin https://github.com/nicksmart02/nicksmart02.github.io.git
git push -u origin main
```

### Pourquoi une erreur 404 ?

| Cause | Solution |
|---|---|
| Dépôt **privé** (GitHub Pages est réservé aux dépôts publics sur un compte gratuit) | *Settings › General › Danger Zone › Change visibility* → Public |
| Pages **non activé** ou mauvaise branche / mauvais dossier | *Settings › Pages* → `main` + `/ (root)` |
| Le **dossier** `portofolio/` a été envoyé au lieu de son contenu → `index.html` n'est pas à la racine | Déplacez les fichiers à la racine, ou ouvrez `…/portofolio/` |
| Mauvaise URL : un dépôt `Portfolio` est servi à `https://nicksmart02.github.io/Portfolio/` (sensible à la casse) | Utilisez l'URL indiquée dans *Settings › Pages* |
| Déploiement pas encore terminé | Attendez la fin dans l'onglet *Actions* |

Le fichier `.nojekyll` (vide) désactive le traitement Jekyll de GitHub : gardez-le.
