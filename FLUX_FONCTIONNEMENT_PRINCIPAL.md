# Flux de Fonctionnement Principal
## Système de Gestion des Présences Élèves par Reconnaissance Faciale

**Cours :** AWS Academy Machine Learning Foundations  
**Projet :** Gestion des Présences par Reconnaissance Faciale avec Amazon Rekognition

---

## Vue d'Ensemble

Ce document décrit en détail le flux de fonctionnement principal du système, depuis la connexion de l'utilisateur jusqu'à l'export de la fiche de présence. Le système repose sur une architecture serverless AWS orchestrée par AWS Lambda.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      FLUX GLOBAL DE L'APPLICATION                       │
│                                                                         │
│  [Connexion] → [Sélection classe] → [Import photo] → [Reconnaissance]  │
│            → [Génération fiche] → [Correction manuelle] → [Export]      │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Flux 1 — Authentification (UC-01)

### Acteurs concernés
- Enseignant
- Administrateur

### Description

L'accès à l'application est sécurisé via **Amazon Cognito**. Chaque utilisateur doit s'authentifier avant d'accéder aux fonctionnalités du système.

### Étapes détaillées

```
1. L'utilisateur ouvre l'application web (front-end).
2. La page de connexion Amazon Cognito est affichée.
3. L'utilisateur saisit son adresse e-mail et son mot de passe.
4. Amazon Cognito vérifie les identifiants.
   ├─ Si valides : un jeton JWT (JSON Web Token) est émis et stocké
   │              côté client (sessionStorage ou localStorage).
   └─ Si invalides : un message d'erreur est affiché, tentative refusée.
5. L'utilisateur est redirigé vers le tableau de bord (Dashboard).
6. Le rôle de l'utilisateur est déterminé (ENSEIGNANT ou ADMINISTRATEUR)
   et l'interface s'adapte en conséquence.
```

### Résultat
- L'utilisateur est connecté et dispose d'un accès sécurisé aux fonctionnalités
  correspondant à son rôle.

---

## Flux 2 — Inscription d'un Étudiant (UC-02) — Rôle : Administrateur

### Acteurs concernés
- Administrateur

### Description

Avant toute prise de présence, l'administrateur doit enregistrer les étudiants dans le système et indexer leurs visages dans la **collection Amazon Rekognition**.

### Étapes détaillées

```
1. L'administrateur accède à la page « Gestion des Étudiants ».
2. Il clique sur « Ajouter un étudiant ».
3. Il renseigne les informations : Nom, Prénom, Classe, Photo d'identité.
4. Il confirme le consentement RGPD de l'étudiant (case à cocher obligatoire).
5. Le formulaire est soumis :
   a. La photo est téléversée dans Amazon S3
      (dossier : photos-etudiants/).
   b. Une requête est envoyée à AWS Lambda via API Gateway.
6. Lambda appelle Amazon Rekognition — IndexFaces :
   ┌─────────────────────────────────────────────────────────────────┐
   │  rekognition.index_faces(                                       │
   │      CollectionId = 'etudiants-collection',                     │
   │      Image = { 'S3Object': { Bucket, Key } },                   │
   │      ExternalImageId = 'student_id',                            │
   │      MaxFaces = 1                                               │
   │  )                                                              │
   └─────────────────────────────────────────────────────────────────┘
7. Rekognition extrait le vecteur de caractéristiques du visage
   et retourne un FaceId unique.
8. Lambda enregistre le profil de l'étudiant dans DynamoDB
   (table : students) :
   {
     student_id    : "STU001",
     name          : "Dupont",
     first_name    : "Pierre",
     class_id      : "6A",
     face_id       : "af3d-4c2e-...",   ← identifiant Rekognition
     photo_s3_path : "s3://bucket/photos-etudiants/STU001.jpg",
     consent_status: "APPROVED",
     created_date  : "2026-03-12"
   }
9. Un message de confirmation est affiché à l'administrateur.
```

### Résultat
- L'étudiant est enregistré dans la base de données.
- Son visage est indexé dans la collection Rekognition et prêt à être reconnu.

---

## Flux 3 — Prise de Présence Automatique (UC-04) — Rôle : Enseignant

C'est le **flux principal** du système. Il se déroule en quatre sous-étapes.

### 3.1 — Import du Média (UC-04a)

```
1. L'enseignant se connecte et accède à la page « Prise de Présence ».
2. Il sélectionne sa classe dans la liste déroulante.
3. Il importe une photo (ou vidéo) de la salle de classe depuis son appareil.
4. Le fichier est téléversé dans Amazon S3
   (dossier : photos-presences/).
5. L'upload vers S3 déclenche automatiquement une fonction AWS Lambda
   via un événement S3 (S3 Event Notification).
```

### 3.2 — Reconnaissance Faciale (UC-04b)

```
Lambda est déclenchée par l'événement S3. Elle orchestre les appels
à Amazon Rekognition selon les étapes suivantes :

ÉTAPE A — Détection des visages
──────────────────────────────
┌─────────────────────────────────────────────────────────────────┐
│  rekognition.detect_faces(                                      │
│      Image = { 'S3Object': { Bucket, Key } }                    │
│  )                                                              │
│  → Retourne : liste de FaceDetails (coordonnées, attributs)     │
└─────────────────────────────────────────────────────────────────┘
   Lambda récupère tous les visages détectés dans l'image.

ÉTAPE B — Comparaison avec la collection (pour chaque visage détecté)
──────────────────────────────────────────────────────────────────────
┌─────────────────────────────────────────────────────────────────┐
│  rekognition.search_faces_by_image(                             │
│      CollectionId = 'etudiants-collection',                     │
│      Image = { 'S3Object': { Bucket, Key } },                   │
│      FaceMatchThreshold = 90,                                   │
│      MaxFaces = 1                                               │
│  )                                                              │
│  → Retourne : FaceMatches[{ FaceId, Similarity (%) }]           │
└─────────────────────────────────────────────────────────────────┘
   Pour chaque visage, Rekognition cherche la correspondance la plus
   proche dans la collection et retourne le FaceId avec un score
   de similarité (confiance).

ÉTAPE C — Résolution des identités
────────────────────────────────────
   Lambda interroge DynamoDB (table : students) pour associer
   chaque FaceId retourné par Rekognition à un étudiant :
   FaceId "af3d-4c2e-..." → student_id "STU001" (Pierre Dupont, 6A)
```

### 3.3 — Génération de la Fiche de Présence

```
Lambda construit la fiche de présence :

   1. Étudiants reconnus (Similarité ≥ seuil)  → statut : PRÉSENT
   2. Visages détectés mais non reconnus        → statut : NON IDENTIFIÉ
   3. Étudiants inscrits en classe, non détectés → statut : ABSENT

   Exemple de fiche générée :
   {
     presence_id   : "PRES_6A_2026-03-12",
     date          : "2026-03-12",
     class_id      : "6A",
     teacher_id    : "PROF001",
     attendance_list: [
       { student_id: "STU001", status: "PRÉSENT",       confidence: 98.5 },
       { student_id: "STU002", status: "PRÉSENT",       confidence: 95.2 },
       { student_id: "STU003", status: "ABSENT",        confidence: 0    },
       { student_id: "STU004", status: "NON IDENTIFIÉ", confidence: 72.1 }
     ],
     photo_s3_path : "s3://bucket/photos-presences/6A_2026-03-12.jpg",
     created_date  : "2026-03-12T09:05:30Z"
   }

   La fiche est enregistrée dans DynamoDB (table : presences).
   Les résultats sont retournés au front-end via API Gateway.
```

### 3.4 — Correction Manuelle et Validation (UC-04c / UC-04d)

```
1. L'enseignant visualise la fiche de présence générée automatiquement.
2. Si des erreurs de reconnaissance sont détectées, il peut :
   ├─ Modifier le statut d'un étudiant (PRÉSENT ↔ ABSENT).
   ├─ Identifier manuellement un visage « NON IDENTIFIÉ ».
   └─ Corriger un faux positif (étudiant marqué présent à tort).
3. L'enseignant clique sur « Valider et Enregistrer ».
4. La fiche corrigée est mise à jour dans DynamoDB :
   ├─ Le champ `corrected: true` est positionné pour les lignes modifiées.
   └─ La date de mise à jour (updated_date) est enregistrée.
5. Un message de confirmation est affiché à l'enseignant.
```

### Résultat du Flux 3
- La fiche de présence est générée, validée et stockée dans DynamoDB.
- Le système a distingué automatiquement les étudiants présents, absents
  et les visages non identifiés.

---

## Flux 4 — Consultation de l'Historique (UC-05) — Rôle : Enseignant / Administrateur

```
1. L'utilisateur accède à la page « Historique des Présences ».
2. Il applique des filtres selon ses besoins :
   ├─ Par étudiant (toutes les séances d'un étudiant donné)
   ├─ Par classe   (toutes les séances d'une classe)
   └─ Par période  (plage de dates)
3. Le front-end envoie une requête GET à API Gateway.
4. Lambda interroge DynamoDB (table : presences) avec les filtres fournis.
5. Les résultats sont retournés et affichés dans un tableau récapitulatif.
```

---

## Flux 5 — Export de la Fiche de Présence (UC-06) — Rôle : Enseignant

```
1. L'utilisateur sélectionne une fiche de présence dans l'historique.
2. Il choisit le format d'export :
   ├─ Export PDF  : génération côté front-end (ex. jsPDF)
   │               → Fichier PDF téléchargeable avec noms, statuts, dates.
   └─ Export CSV  : génération côté front-end (ex. PapaParse)
                   → Colonnes : ID Étudiant, Nom, Prénom, Date, Statut.
3. Le fichier est généré et téléchargé automatiquement dans le navigateur.
```

---

## Schéma Récapitulatif du Flux Principal

```
┌──────────────┐     (1) Connexion       ┌─────────────────────┐
│  Enseignant  │ ──────────────────────▶ │   Amazon Cognito    │
│ / Admin      │ ◀────────────────────── │   (JWT Token)       │
└──────────────┘     Accès autorisé      └─────────────────────┘
       │
       │ (2) Upload photo de classe
       ▼
┌──────────────────────────┐
│       Amazon S3          │
│  (photos-presences/)     │
└──────────────┬───────────┘
               │ (3) Événement S3 déclenche
               ▼
┌──────────────────────────┐
│       AWS Lambda         │
│   (orchestration Python) │
└────────┬──────────┬──────┘
         │          │
         │ (4a)     │ (4b)
         ▼          ▼
┌──────────────┐  ┌──────────────────┐
│   Amazon     │  │  Amazon DynamoDB  │
│ Rekognition  │  │  (table students) │
│ DetectFaces  │  │  Résolution       │
│ SearchFaces  │  │  FaceId → Étudiant│
└──────┬───────┘  └────────┬─────────┘
       │                   │
       └──────────┬────────┘
                  │ (5) Génération fiche
                  ▼
         ┌──────────────────────┐
         │  Amazon DynamoDB     │
         │  (table presences)   │
         │  Sauvegarde résultat │
         └──────────┬───────────┘
                    │
                    │ (6) Résultats via API Gateway
                    ▼
         ┌──────────────────────┐
         │   Front-End (Web)    │
         │  Affichage fiche     │
         │  Correction manuelle │
         │  Export PDF / CSV    │
         └──────────────────────┘
```

---

## Règles Métier Importantes

| Règle | Description |
|---|---|
| **Seuil de confiance** | Un visage est marqué « PRÉSENT » uniquement si le score de similarité Rekognition est ≥ 90 %. En dessous, il est marqué « NON IDENTIFIÉ ». |
| **Consentement RGPD** | Un étudiant ne peut être indexé dans la collection Rekognition que si son consentement explicite a été enregistré. |
| **Correction manuelle** | L'enseignant a toujours la possibilité de corriger le résultat automatique avant validation finale. |
| **Qualité photo** | La photo importée doit avoir une résolution minimale de 640 × 480 px et les visages doivent être bien éclairés et de face pour garantir un taux de reconnaissance ≥ 95 %. |
| **Droit à l'effacement** | La suppression d'un étudiant entraîne la suppression de ses données dans DynamoDB, le retrait de son FaceId dans la collection Rekognition et la suppression de sa photo dans S3. |

---

## Gestion des Erreurs

| Situation | Comportement du système |
|---|---|
| Photo de mauvaise qualité | Lambda retourne une erreur, le front-end invite l'enseignant à importer une meilleure photo. |
| Aucun visage détecté | Lambda retourne une liste vide, la fiche affiche tous les étudiants comme « ABSENTS ». |
| Timeout Lambda (> 5 s) | CloudWatch enregistre l'erreur ; un message d'avertissement est affiché à l'enseignant. |
| Étudiant non indexé | Le visage apparaît comme « NON IDENTIFIÉ » ; l'enseignant peut l'identifier manuellement. |
| Erreur réseau / AWS | Un message d'erreur générique est affiché ; l'opération peut être relancée. |

---

## Références

| Document | Description |
|---|---|
| [`CAHIER_DES_CHARGES.md`](CAHIER_DES_CHARGES.md) | Exigences fonctionnelles et non fonctionnelles complètes |
| [`DIAGRAMME_CAS_UTILISATION.md`](DIAGRAMME_CAS_UTILISATION.md) | Diagrammes UML des cas d'utilisation |
| [`GUIDE_SETUP_AWS_MEMBRE_A.md`](GUIDE_SETUP_AWS_MEMBRE_A.md) | Configuration détaillée de l'infrastructure AWS |
| [`REPARTITION_TACHES.md`](REPARTITION_TACHES.md) | Planning et répartition des tâches |
