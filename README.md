# 🌆 Commune de Mboro

Site web officiel de la **Commune de Mboro**, présentant les quartiers, les associations, les statistiques locales et des informations utiles pour les habitants et les visiteurs.

🔗 **Lien du site en ligne :** [https://phina-d.github.io/commune-de-mboro/](https://phina-d.github.io/commune-de-mboro/)

---

## 🚀 Aperçu

Le site a été conçu avec une interface moderne et responsive, permettant de :

- Découvrir les **quartiers** de la commune 🏘️  
- Visualiser les **associations locales** 👥  
- Consulter les **statistiques dynamiques** 📊  
- Lire la page **À propos** et découvrir l’identité de Mboro 🌍  
- Naviguer facilement grâce à une **barre de navigation fluide** et un **footer complet** avec liens sociaux.

---

## 🛠️ Technologies utilisées

| Outil | Description |
|-------|--------------|
| ⚛️ **React.js** | Framework JavaScript principal pour le front-end |
| 🎨 **CSS / Tailwind / Custom Styles** | Pour un design propre, moderne et responsive |
| ⚡ **Vite** | Outil de build rapide pour React |
| 🌐 **GitHub Pages** | Hébergement gratuit du site statique |
| 📊 **Recharts** (optionnel) | Pour les graphiques et statistiques |

---

## 📂 Structure du projet

commune-de-mboro/
├── public/ # Images et fichiers publics
├── src/
│ ├── components/ # Navbar, Footer, Cards, etc.
│ ├── pages/ # Home, Quartiers, Associations, Statistiques, etc.
│ ├── data/ # Données locales (quartiers, associations, etc.)
│ ├── App.jsx # Point d’entrée React
│ └── main.jsx # Initialisation du projet
├── dist/ # Fichiers de production (générés par Vite)
├── package.json
├── vite.config.mjs
└── README.md


---

## ⚙️ Commandes utiles

| Commande | Action |
|-----------|--------|
| `npm install` | Installe les dépendances |
| `npm run dev` | Lance le site en mode développement |
| `npm run build` | Crée une version de production dans le dossier `dist/` |
| `npm run deploy` | Déploie automatiquement sur GitHub Pages |

---

## 🧩 Déploiement sur GitHub Pages

Le site est configuré avec la base suivante dans le fichier `vite.config.mjs` :

```js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  base: "/commune-de-mboro/", // Nom exact du dépôt GitHub
});

👩🏽‍💼 Auteur
Jojo Diouf

🏛️ Crédits et droits

© 2025 Commune de Mboro – Tous droits réservés.
Développé avec ❤️ et rigueur par Jojo Diouf.
