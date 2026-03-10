# Guide d'assistance par IA (GitHub Copilot)

Ce document résume ce sur quoi GitHub Copilot **peut vous aider** et ce sur quoi il **ne pourra pas intervenir** dans le cadre de ce projet.

---

## ✅ Ce sur quoi GitHub Copilot peut vous aider

### 1. Code Front-End (Membre B)
- Générer la structure HTML/CSS de chaque page (connexion, tableau de bord, upload photo, fiche de présence).
- Écrire les composants JavaScript (ou React) : formulaires, appels `fetch`/`axios` vers l'API.
- Implémenter l'export CSV (manipulation de tableaux JS) et l'export PDF (via une bibliothèque comme `jsPDF`).
- Conseils sur la responsivité (CSS Flexbox / Grid, media queries).
- Revue et correction de code front-end.

### 2. Fonctions AWS Lambda — Python (Membre A)
- Écrire le code Python complet des fonctions Lambda :
  - **IndexFaces** : téléversement vers S3, appel `index_faces` sur Amazon Rekognition, enregistrement dans DynamoDB.
  - **SearchFacesByImage** : appel `search_faces_by_image`, récupération des identités reconnues, génération de la fiche de présence.
  - **Gestion des étudiants** : CRUD DynamoDB (tables `students`, `presences`).
- Écrire les politiques IAM minimales (JSON) pour les rôles Lambda.
- Écrire les templates **AWS SAM** ou **CloudFormation** pour déployer l'infrastructure en code (Infrastructure as Code).
- Écrire les tests unitaires Python pour les Lambdas (avec `moto` pour mocker les services AWS).
- Corriger les erreurs et exceptions dans le code Python.

### 3. Intégration Front ↔ Back (Membres A & B)
- Configurer les appels au SDK AWS côté front (AWS SDK for JavaScript v3) ou via API Gateway.
- Gérer l'authentification avec **Amazon Cognito** (flux Hosted UI, JWT, Amplify JS).
- Gérer les CORS sur API Gateway.

### 4. Diagrammes UML en texte (Membre C)
- Générer les diagrammes au format **PlantUML** ou **Mermaid** :
  - Diagramme de cas d'utilisation.
  - Diagramme de séquence (flux de prise de présence).
  - Diagramme de composants / déploiement (architecture AWS).

### 5. Documentation et rédaction (Membre C)
- Améliorer, compléter ou reformuler le cahier des charges et le document projet.
- Proposer un plan de diapositives pour le PowerPoint (titres, structure, contenu de chaque slide).
- Rédiger les commentaires et la documentation du code (docstrings Python, JSDoc).

### 6. Débogage & revue de code
- Identifier les bugs et proposer des corrections dans tout le code produit.
- Suggérer des améliorations de performance ou de sécurité.

---

## ❌ Ce sur quoi GitHub Copilot ne peut pas intervenir

### 1. Accès et configuration réels de l'environnement AWS
- Créer ou configurer directement les ressources AWS (bucket S3, collection Rekognition, tables DynamoDB, User Pool Cognito, fonctions Lambda) — cela requiert vos **identifiants AWS Academy** et l'accès à la **console AWS** ou au CLI.
- Déployer le code sur votre compte AWS.
- Générer ou gérer vos clés d'accès AWS (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`).

### 2. Données biométriques réelles
- Indexer de vrais visages d'étudiants dans une collection Rekognition (nécessite un accès AWS actif).
- Effectuer une vraie reconnaissance faciale sur une photo réelle.

### 3. Fichiers binaires et multimédias
- Créer le fichier **PowerPoint** (`.pptx`) ou le **PDF** final du document projet — il fournit uniquement la structure et le contenu en texte/markdown.
- Capturer des **captures d'écran** de l'application en cours d'exécution.

### 4. Exécution de l'application
- Lancer ou tester l'application en dehors du dépôt local (pas d'accès Internet vers AWS depuis cet environnement sandbox).

---

## 💡 Recommandation pratique

Pour tirer le meilleur parti de l'assistance IA :

1. **Demandez du code** : décrivez précisément la fonctionnalité ou la fonction Lambda souhaitée.
2. **Fournissez le contexte** : partagez les noms de vos ressources AWS (nom du bucket S3, nom de la collection Rekognition, noms des tables DynamoDB) pour que le code généré soit directement utilisable.
3. **Validez sur AWS** : après avoir copié le code dans votre environnement AWS Academy, testez-le depuis la console ou le CLI avant de l'intégrer au front-end.
4. **Signalez les erreurs** : collez les messages d'erreur obtenus dans AWS (logs CloudWatch, erreurs console) pour obtenir un débogage ciblé.
