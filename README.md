# AFROSTYLE SHOP — Site Vitrine

Un site vitrine statique pour une marque de vêtements africains modernes.
Conçu avec HTML5, CSS3 pur — aucun JavaScript, aucun framework.

---

## 📁 Structure du projet

```
afrostyle-shop/
├── index.html       → Page d'accueil
├── produits.html    → Catalogue produits
├── apropos.html     → Page À propos
├── contact.html     → Page Contact
├── css/
│   └── style.css    → Feuille de style unique (toutes les pages)
├── images/          → Dossier pour vos images locales
└── README.md        → Ce fichier
```

---

## 🚀 Ouvrir le site

Aucune installation requise. Il suffit d'ouvrir `index.html` dans votre navigateur.

---

## 🎨 Dépendances externes (CDN — nécessite Internet)

| Ressource       | Usage                          |
|-----------------|--------------------------------|
| Google Fonts    | Playfair Display + DM Sans     |
| Font Awesome 6  | Icônes (header, footer, etc.)  |
| Unsplash        | Images produits (démo)         |

Pour la production, remplacez les images Unsplash par vos propres photos.

---

## 🧱 Choix techniques

- **HTML5 sémantique** : `<header>`, `<nav>`, `<section>`, `<footer>` pour une structure claire
- **CSS Grid + Flexbox** : mise en page responsive sans framework
- **Variables CSS** : palette de couleurs centralisée dans `:root`
- **Media queries** : adaptations tablette (≤ 900px) et mobile (≤ 640px)
- **Transitions CSS** : effets hover sur les cartes et boutons
- **Aucun JavaScript** : accessibilité et performance maximales

---

## 📄 Pages

| Page           | Fichier          | Description                         |
|----------------|------------------|-------------------------------------|
| Accueil        | `index.html`     | Hero, produits populaires, avantages|
| Produits       | `produits.html`  | Grille catalogue (8 produits)       |
| À propos       | `apropos.html`   | Histoire, valeurs, équipe, stats    |
| Contact        | `contact.html`   | Formulaire + informations contact   |

---

## ✏️ Personnaliser

1. **Couleurs** → modifier les variables dans `:root` dans `css/style.css`
2. **Logo** → changer le texte dans `.header__logo` de chaque page
3. **Images** → remplacer les URLs Unsplash par vos photos dans `/images/`
4. **Produits** → dupliquer/modifier les `.product-card` dans `produits.html`
5. **Contacts** → mettre à jour le numéro, email et adresse dans chaque footer

---

*Projet réalisé avec ❤️ pour AFROSTYLE SHOP — Dakar, Sénégal*
