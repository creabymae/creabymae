CREA BY MAE - Site prêt à déployer
==================================

Ce projet est une petite application React (Vite) prête à être déployée sur Vercel (ou Netlify).
Le front-end propose un outil simple de personnalisation de tasses et une simulation de commande (stockée localement).

Fichiers clés :
- package.json : scripts pour dev/build
- index.html : point d'entrée
- src/ : code source (App.jsx, MugCustomizer.jsx, styles.css)
- src/assets/logo.jpg : ton logo intégré

Pour lancer localement :
1. Avoir Node.js installé (version 18+ recommandée).
2. Dans un terminal :
   npm install
   npm run dev
3. Ouvrir http://localhost:5173

Déployer sur Vercel (très simple, pas de configuration requise) :
1. Créer un compte sur https://vercel.com (gratuit).
2. Cliquer sur "New Project" → "Import from Git Repository".
3. Pousser ce dossier sur GitHub/GitLab/Bitbucket, puis sélectionner le repo.
4. Vercel détecte automatiquement Vite + React. Cliquer sur Deploy.
5. Votre site sera en ligne en quelques secondes.

Si vous préférez, je peux vous aider à :
- Pousser le projet sur un repo GitHub et déployer sur Vercel (je vous explique chaque étape).
- Mettre en place un backend minimal (Node/Express) pour recevoir les commandes et stocker les images.
- Intégrer un paiement (Stripe) et la génération d'un PDF d'impression 300 DPI.

--- Fin
