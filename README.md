# Gestion Scolaire — Guide de mise en ligne (depuis un téléphone)

Ce dossier contient une application web complète et prête à héberger.
Tu n'as **rien à installer** sur ton téléphone : GitHub et Vercel
construisent le site pour toi, en ligne.

⚠️ **Important — stockage des données**
Cette version enregistre les données dans le navigateur de chaque
appareil (localStorage). C'est parfait pour tester ou pour un usage sur
un seul poste, mais **les données ne sont pas partagées** entre
plusieurs téléphones/ordinateurs. Pour que plusieurs employés du même
établissement voient les mêmes données, il faudra brancher une vraie
base de données en ligne (voir la section "Étape suivante" en bas).

---

## Étape 1 — Créer un compte GitHub (5 min)

1. Va sur **github.com** depuis ton navigateur
2. Crée un compte gratuit
3. Une fois connecté, appuie sur le **+** en haut à droite → **New repository**
4. Nom du dépôt : `gestion-scolaire` (ou ce que tu veux)
5. Laisse-le en **Public** ou **Private**, peu importe
6. Clique **Create repository**

## Étape 2 — Envoyer les fichiers du projet

1. Sur la page du dépôt vide, clique **uploading an existing file**
   (ou menu **Add file → Upload files**)
2. Depuis ton téléphone, sélectionne **tous les fichiers et dossiers**
   de ce projet (télécharge d'abord le zip que je t'ai fourni, puis
   choisis-le depuis tes téléchargements — certains navigateurs
   mobiles proposent d'extraire le zip automatiquement ; sinon utilise
   une appli gratuite "Files"/"Mes fichiers" pour le décompresser avant
   l'envoi)
3. Écris un message de commit (ex : "Premier envoi") et valide
   **Commit changes**

## Étape 3 — Déployer sur Vercel (5 min, gratuit)

1. Va sur **vercel.com**
2. **Sign up** → choisis **Continue with GitHub** (connecte les deux comptes)
3. Clique **Add New → Project**
4. Choisis ton dépôt `gestion-scolaire` dans la liste → **Import**
5. Vercel détecte automatiquement qu'il s'agit d'un projet **Vite** —
   ne change rien aux réglages proposés
6. Clique **Deploy**
7. Patiente 1 à 2 minutes → une URL du type
   `https://gestion-scolaire-xxxx.vercel.app` apparaît

**C'est en ligne.** Cette adresse est utilisable par n'importe qui,
depuis n'importe quel téléphone ou ordinateur, sans rien installer.

*(Netlify fonctionne exactement pareil si tu préfères : netlify.com →
Sign up with GitHub → Add new site → Import an existing project.)*

## Étape 4 — Installer comme une application (PWA basique)

Sur le téléphone d'un utilisateur, ouvre l'URL Vercel dans Chrome →
menu **⋮ → Ajouter à l'écran d'accueil**. Une icône apparaît, l'appli
s'ouvre en plein écran comme une vraie application.

---

## Étape suivante — passer au multi-appareils (recommandé avant de vendre)

Pour que **tous les postes du même établissement partagent les mêmes
données** (indispensable pour un vrai usage en établissement), il
faut remplacer `src/storagePolyfill.js` par une vraie base de données
en ligne. La solution la plus simple à brancher est **Supabase**
(gratuit pour démarrer, base PostgreSQL réelle, authentification
sécurisée incluse). C'est une étape de développement — fais-le faire
par un développeur ou demande-moi de l'implémenter dans une prochaine
étape.

## Rappel de sécurité avant toute vente

- Les mots de passe sont actuellement stockés en clair (mode démo) —
  à corriger avec un vrai hachage avant toute mise en production
- Prévoir des CGU/politique de confidentialité (données d'élèves
  mineurs)
