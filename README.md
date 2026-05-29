# 📚 Markdown to PDF Book Generator

Une application web qui transforme vos fichiers Markdown en beaux livres PDF formatés professionnellement.

## ✨ Fonctionnalités

- 📤 Upload de fichiers Markdown
- 🎨 Couleurs automatiques basées sur le thème
- 📖 Page de garde + Page de couverture avec résumé
- 📑 Table des matières automatique
- 🎯 Numérotation des pages
- 💾 Téléchargement en PDF haute qualité
- 🎭 Design responsif et moderne

## 🛠️ Stack Technique

### Frontend
- React 18 + TypeScript
- Tailwind CSS + Shadcn/ui
- Vite (bundler)

### Backend
- Node.js + Express
- Puppeteer (génération PDF haute qualité)
- Vibrant.js (extraction couleurs du thème)
- Marked.js (parsing Markdown)

## 🚀 Démarrage Rapide

### Installation

```bash
# Clone le repo
git clone https://github.com/huangugu/markdown-to-pdf-book.git
cd markdown-to-pdf-book

# Installation frontend
cd frontend
npm install

# Installation backend (dans un autre terminal)
cd backend
npm install
```

### Lancement

```bash
# Terminal 1: Backend
cd backend
npm run dev
# Serveur sur http://localhost:5000

# Terminal 2: Frontend
cd frontend
npm run dev
# App sur http://localhost:3000
```

## 📝 Utilisation

1. Entrez le **nom de l'auteur**
2. Sélectionnez un **thème** (Fantasy, Science-Fiction, Romance, etc.)
3. Uploadez votre fichier **Markdown**
4. Prévisualisez le PDF
5. Téléchargez le livre final

## 📁 Structure du Projet

```
markdown-to-pdf-book/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── FileUploader.tsx
│   │   │   ├── FormPanel.tsx
│   │   │   └── PreviewPanel.tsx
│   │   ├── pages/
│   │   │   └── App.tsx
│   │   ├── services/
│   │   │   └── api.ts
│   │   └── styles/
│   │       └── globals.css
│   ├── package.json
│   └── vite.config.ts
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   │   └── pdf.ts
│   │   ├── services/
│   │   │   ├── colorService.ts
│   │   │   ├── pdfService.ts
│   │   │   └── markdownService.ts
│   │   ├── utils/
│   │   │   └── themes.ts
│   │   └── server.ts
│   ├── package.json
│   └── tsconfig.json
└── README.md
```

## 🎨 Système de Couleurs

Le système génère automatiquement une palette de 5 couleurs basée sur le thème :
- **Couleur primaire** (titre, accents)
- **Couleur secondaire** (sous-titres)
- **Neutre** (texte, fonds)
- **Accent** (highlights)
- **Fond** (page)

## 📄 Format du PDF

- **Page de garde** : Titre + Auteur + Thème + Couleurs thématiques
- **Table des matières** : Générée automatiquement
- **Contenu** : Mise en page professionnelle
- **Page de couverture** : Résumé généré par IA + informations du livre

## 🐳 Docker (Optionnel)

```bash
docker-compose up
```

## 📦 Dépendances Principales

### Frontend
- react: ^18.2.0
- tailwindcss: ^3.3.0
- axios: ^1.6.0
- lucide-react: ^0.263.0

### Backend
- express: ^4.18.0
- puppeteer: ^21.0.0
- marked: ^11.0.0
- vibrant: ^3.2.1
- multer: ^1.4.5-lts.1

## 📝 License

MIT

## 👤 Auteur

Créé par Huang - 2025

## 🤝 Support

Pour des questions ou des bugs, ouvrez une issue sur GitHub.
