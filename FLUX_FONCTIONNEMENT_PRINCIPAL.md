# Flux de Fonctionnement Principal
## Système de Gestion des Présences Élèves par Reconnaissance Faciale

**Cours :** AWS Academy Machine Learning Foundations  
**Projet :** Gestion des Présences par Reconnaissance Faciale avec Amazon Rekognition  
**Région AWS :** `us-east-1` (US East — N. Virginia)

> Ce document décrit le flux de fonctionnement principal tel qu'implémenté par le **Membre A** (Architecte Cloud). Les noms de ressources, les schémas de données et les appels d'API sont conformes au [`GUIDE_SETUP_AWS_MEMBRE_A.md`](GUIDE_SETUP_AWS_MEMBRE_A.md).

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

## Ressources AWS utilisées

| Ressource | Nom |
|---|---|
| Bucket S3 | `presences-faciales-photos-2026` |
| Dossier photos étudiants | `photos-etudiants/` |
| Dossier photos présences | `photos-presences/{className}/{date}/` |
| Collection Rekognition | `etudiants-collection` |
| Table DynamoDB étudiants | `students` |
| Table DynamoDB présences | `presences` |
| Rôle IAM Lambda | `LabRole` (AWS Academy) ou `lambda-presences-faciales-role` (compte standard) |
| Lambda 1 | `IndexFaces` |
| Lambda 2 | `SearchFacesByImage` |
| Lambda 3 | `ManageStudents` |
| Lambda 4 | `GetPresences` |
| Lambda 5 | `CorrectPresence` |
| User Pool Cognito | `presences-faciales-userpool` |
| API Gateway | `presences-faciales-api` (stage : `prod`) |

---

## Flux 1 — Authentification (UC-01)

### Acteurs concernés
- Enseignant
- Administrateur

### Description

L'accès à l'application est sécurisé via **Amazon Cognito** (`presences-faciales-userpool`). Chaque utilisateur doit s'authentifier avant d'accéder aux fonctionnalités du système.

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

Avant toute prise de présence, l'administrateur doit enregistrer les étudiants dans le système et indexer leurs visages dans la **collection Amazon Rekognition** (`etudiants-collection`).

### Étapes détaillées

```
1. L'administrateur accède à la page « Gestion des Étudiants ».
2. Il clique sur « Ajouter un étudiant ».
3. Il renseigne : Nom (lastName), Prénom (firstName), Classe (className),
   Photo d'identité (imageBase64).
4. Le formulaire est soumis via une requête POST vers l'API Gateway :
   POST https://<api-id>.execute-api.us-east-1.amazonaws.com/prod/students/index
   Body JSON :
   {
     "firstName"  : "Pierre",
     "lastName"   : "Dupont",
     "className"  : "Terminale-A",
     "imageBase64": "<photo encodée en base64>"
   }
5. La fonction Lambda `IndexFaces` (Python 3.12, timeout 30 s) est déclenchée.
   Elle effectue les opérations suivantes :

   a. Génère un identifiant unique : studentId = uuid.uuid4()
   b. Décode la photo et l'uploade dans S3 :
      Clé S3 : photos-etudiants/{studentId}.jpg
      Bucket : presences-faciales-photos-2026
   c. Indexe le visage dans la collection Rekognition :
   ┌─────────────────────────────────────────────────────────────────┐
   │  rekognition.index_faces(                                       │
   │      CollectionId    = 'etudiants-collection',                  │
   │      Image           = { 'S3Object': { Bucket, Key } },         │
   │      ExternalImageId = studentId,   ← clé de résolution        │
   │      MaxFaces        = 1,                                       │
   │      QualityFilter   = 'AUTO'                                   │
   │  )                                                              │
   │  → Retourne : FaceRecords[{ Face: { FaceId, ... } }]            │
   └─────────────────────────────────────────────────────────────────┘
   d. Récupère le faceId dans la réponse Rekognition.
   e. Enregistre le profil de l'étudiant dans DynamoDB (table : students) :
   {
     "studentId"  : "<uuid>",
     "firstName"  : "Pierre",
     "lastName"   : "Dupont",
     "className"  : "Terminale-A",
     "photoS3Key" : "photos-etudiants/<uuid>.jpg",
     "faceId"     : "<uuid-rekognition>",
     "createdAt"  : "2026-03-12T09:00:00+00:00"
   }
6. La Lambda retourne une réponse JSON au front-end :
   { "message": "Étudiant indexé avec succès.", "studentId": "...", "faceId": "..." }
7. Un message de confirmation est affiché à l'administrateur.
```

> ⚠️ Si aucun visage n'est détecté dans la photo (mauvaise qualité, pas de visage),
> Rekognition retourne une liste `FaceRecords` vide. La Lambda retourne alors une
> erreur 400 : `"Aucun visage détecté dans la photo."`.

### Résultat
- L'étudiant est enregistré dans DynamoDB (table `students`).
- Son `faceId` est indexé dans la collection Rekognition et prêt à être reconnu.
- L'`ExternalImageId` étant égal au `studentId`, aucune requête DynamoDB
  supplémentaire ne sera nécessaire lors de la reconnaissance.

---

## Flux 3 — Prise de Présence Automatique (UC-04) — Rôle : Enseignant

C'est le **flux principal** du système. Il se déroule en quatre sous-étapes.

### 3.1 — Import du Média (UC-04a)

```
1. L'enseignant se connecte et accède à la page « Prise de Présence ».
2. Il sélectionne sa classe dans la liste déroulante (ex : "Terminale-A").
3. Il importe une photo de la salle de classe depuis son appareil
   (la photo est encodée en base64 côté front-end).
4. Le front-end envoie une requête POST à l'API Gateway :
   POST https://<api-id>.execute-api.us-east-1.amazonaws.com/prod/presences
   Body JSON :
   {
     "imageBase64": "<photo de classe encodée en base64>",
     "className"  : "Terminale-A",
     "date"       : "2026-03-12"
   }
5. La fonction Lambda `SearchFacesByImage` (Python 3.12, timeout 30 s)
   est déclenchée par l'API Gateway.
```

> 📝 **Note importante :** la Lambda est déclenchée par un **appel direct à l'API Gateway**
> (et non par un événement S3). La photo est transmise en base64 dans le corps de la requête.
> La Lambda upload ensuite la photo dans S3 elle-même, pour archivage.

### 3.2 — Reconnaissance Faciale (UC-04b)

```
La fonction Lambda `SearchFacesByImage` orchestre les opérations suivantes :

ÉTAPE A — Détection de tous les visages dans la photo
──────────────────────────────────────────────────────
┌─────────────────────────────────────────────────────────────────┐
│  rekognition.detect_faces(                                      │
│      Image = { 'Bytes': image_bytes }                           │
│  )                                                              │
│  → Retourne : FaceDetails[] (coordonnées, qualité, attributs)   │
└─────────────────────────────────────────────────────────────────┘
   Lambda récupère le nombre total de visages détectés dans
   l'image — ce chiffre sert à identifier les visages
   « NON IDENTIFIÉS » (détectés mais non reconnus).

ÉTAPE B — Comparaison avec la collection
──────────────────────────────────────────
┌─────────────────────────────────────────────────────────────────┐
│  rekognition.search_faces_by_image(                             │
│      CollectionId        = 'etudiants-collection',              │
│      Image               = { 'Bytes': image_bytes },            │
│      MaxFaces            = 50,                                  │
│      FaceMatchThreshold  = 90.0   ← seuil PRÉSENT (%)          │
│  )                                                              │
│  → Retourne : FaceMatches[{                                     │
│        Face: { ExternalImageId (= studentId), Similarity }      │
│    }]                                                           │
└─────────────────────────────────────────────────────────────────┘
   Pour chaque correspondance retournée (Similarity ≥ 90 %),
   l'ExternalImageId est directement le studentId — aucune
   requête DynamoDB supplémentaire n'est nécessaire.

ÉTAPE C — Résolution des identités et attribution des statuts
──────────────────────────────────────────────────────────────
   Trois cas possibles pour chaque étudiant / visage :
   ┌──────────────────────────────────────────────────────────┐
   │ Etudiant reconnu (Similarity ≥ 90 %)  → PRÉSENT         │
   │ Visage détecté, non reconnu (< 90 %)  → NON IDENTIFIÉ   │
   │ Etudiant inscrit, aucun visage détecté → ABSENT          │
   └──────────────────────────────────────────────────────────┘
```

### 3.3 — Génération de la Fiche de Présence

```
Lambda construit la fiche de présence en croisant :
  - la liste des étudiants inscrits dans la classe (scan DynamoDB table students)
  - les correspondances retournées par Rekognition (FaceMatches)
  - le nombre de visages détectés mais non reconnus (detect_faces vs FaceMatches)

Attribution des statuts :
  1. studentId dans FaceMatches (Similarity ≥ 90 %) → statut : PRÉSENT
  2. Visage détecté dans l'image mais non reconnu   → statut : NON IDENTIFIÉ
  3. Étudiant inscrit, aucun visage correspondant   → statut : ABSENT

Un seul enregistrement DynamoDB est créé par session dans la table presences :
{
  "presenceId"    : "PRES_TerminaleA_2026-03-12",   ← clé de partition (PK)
  "date"          : "2026-03-12",
  "className"     : "Terminale-A",
  "teacherId"     : "PROF001",
  "photoS3Key"    : "photos-presences/Terminale-A/2026-03-12/<uuid>.jpg",
  "attendanceList": [
    { "studentId": "uuid1", "status": "PRÉSENT",        "confidence": 98.5, "corrected": false },
    { "studentId": "uuid2", "status": "PRÉSENT",        "confidence": 95.2, "corrected": false },
    { "studentId": "uuid3", "status": "ABSENT",         "confidence": 0,    "corrected": false },
    { "studentId": "uuid4", "status": "NON IDENTIFIÉ",  "confidence": 0,    "corrected": false }
  ],
  "createdDate"   : "2026-03-12T09:05:30Z"
}

La Lambda retourne la fiche consolidée au front-end via API Gateway :
{
  "presenceId"       : "PRES_TerminaleA_2026-03-12",
  "className"        : "Terminale-A",
  "date"             : "2026-03-12",
  "totalStudents"    : 28,
  "presentCount"     : 25,
  "absentCount"      : 2,
  "unidentifiedCount": 1,
  "presences"        : [
    { "studentId": "uuid1", "firstName": "Pierre", "lastName": "Dupont",  "status": "PRÉSENT",       "confidence": 98.5 },
    { "studentId": "uuid2", "firstName": "Marie",  "lastName": "Martin",  "status": "PRÉSENT",       "confidence": 95.2 },
    { "studentId": "uuid3", "firstName": "Jean",   "lastName": "Bernard", "status": "ABSENT",         "confidence": 0    },
    { "studentId": "uuid4", "firstName": "?",      "lastName": "?",       "status": "NON IDENTIFIÉ",  "confidence": 0    },
    ...
  ]
}
```

### 3.4 — Correction Manuelle et Validation (UC-04c / UC-04d)

```
1. L'enseignant visualise la fiche de présence générée automatiquement.
2. Si des erreurs de reconnaissance sont détectées, il peut :
   ├─ Modifier le statut d'un étudiant (PRÉSENT ↔ ABSENT).
   ├─ Identifier manuellement un visage « NON IDENTIFIÉ »
   │  (associer le visage à un étudiant de la classe).
   └─ Corriger un faux positif (étudiant marqué PRÉSENT à tort).
3. L'enseignant clique sur « Valider et Enregistrer ».
4. Le front-end envoie les corrections via une requête PATCH à API Gateway :
   PATCH /presences/{presenceId}
   Body JSON :
   {
     "corrections": [
       { "studentId": "<uuid>", "newStatus": "ABSENT" },
       { "studentId": "<uuid>", "newStatus": "PRÉSENT" }
     ]
   }
5. La fonction Lambda `CorrectPresence` (Python 3.12, timeout 30 s) est déclenchée.
   Elle effectue les opérations suivantes :
   a. Récupère la fiche existante dans DynamoDB (table : presences) via get_item.
   b. Pour chaque correction reçue, met à jour l'entrée correspondante
      dans attendanceList :
      ├─ Le champ corrected = true est positionné.
      ├─ Le nouveau statut (newStatus) remplace l'ancien statut.
      └─ La confidence est remise à 0 si le nouveau statut est ABSENT
         ou NON IDENTIFIÉ.
   c. Met à jour le champ lastCorrectedAt (horodatage ISO 8601).
   d. Sauvegarde la fiche mise à jour via put_item.
6. Un message de confirmation est affiché à l'enseignant.
```

### Résultat du Flux 3
- La fiche de présence est générée, validée et stockée dans DynamoDB
  (un seul enregistrement par session dans la table `presences`, avec
  `attendanceList` embarquant les statuts de tous les étudiants).
- Le système a distingué automatiquement :
  - les étudiants **PRÉSENTS** (similarity ≥ 90 %),
  - les visages **NON IDENTIFIÉS** (détectés mais non reconnus),
  - les étudiants **ABSENTS** (inscrits en classe mais non détectés).

---

## Flux 4 — Gestion des Étudiants (UC-02) — Rôle : Administrateur

La fonction Lambda `ManageStudents` expose les opérations CRUD suivantes :

```
GET  /students?className=Terminale-A  → Liste les étudiants d'une classe
GET  /students/{studentId}            → Détail d'un étudiant
DELETE /students/{studentId}          → Supprime un étudiant :
  1. Supprime le faceId de la collection Rekognition (delete_faces).
  2. Supprime la photo de S3 (delete_object).
  3. Supprime l'enregistrement de DynamoDB (table : students).
```

---

## Flux 5 — Consultation de l'Historique (UC-05) — Rôle : Enseignant / Administrateur

```
1. L'utilisateur accède à la page « Historique des Présences ».
2. Il applique des filtres selon ses besoins :
   ├─ Par étudiant (toutes les séances d'un étudiant donné)
   ├─ Par classe   (toutes les séances d'une classe)
   └─ Par période  (plage de dates)
3. Le front-end envoie une requête GET à API Gateway :
   GET /presences?className=Terminale-A&startDate=2026-03-01&endDate=2026-03-31
   GET /presences?studentId=<uuid>
   GET /presences/{presenceId}
4. La fonction Lambda `GetPresences` (Python 3.12, timeout 30 s) est déclenchée.
   Elle scanne la table DynamoDB `presences` avec les filtres fournis :
   ├─ Filtre par className   : Attr('className').eq(className)
   ├─ Filtre par startDate   : Attr('date').gte(startDate)
   ├─ Filtre par endDate     : Attr('date').lte(endDate)
   └─ Filtre par studentId   : appliqué en Python sur attendanceList (status = PRÉSENT)
5. Les résultats sont triés par date décroissante et retournés au front-end.
6. Les résultats sont affichés dans un tableau récapitulatif.
```

---

## Flux 6 — Export de la Fiche de Présence (UC-06) — Rôle : Enseignant

```
1. L'utilisateur sélectionne une fiche de présence dans l'historique.
2. Il choisit le format d'export :
   ├─ Export PDF  : génération côté front-end (ex. jsPDF)
   │               → Fichier PDF téléchargeable avec noms, statuts, dates.
   └─ Export CSV  : génération côté front-end (ex. PapaParse)
                   → Colonnes : studentId, Nom, Prénom, Date, Statut.
3. Le fichier est généré et téléchargé automatiquement dans le navigateur.
```

---

## Schéma Récapitulatif du Flux Principal

```
┌──────────────┐  (1) POST /students/index  ┌─────────────────────────┐
│  Admin       │ ─────────────────────────▶ │  Lambda : IndexFaces    │
│  (inscription│ ◀───── studentId, faceId── │  (Python 3.12, 30 s)    │
│   étudiant)  │                            └──────┬──────────┬────────┘
└──────────────┘                                   │          │
                                           (2) S3  │  (3) Rekognition
                                           upload  │  index_faces()
                                           photo   │
                                                   ▼          ▼
                                         ┌──────────┐  ┌──────────────────┐
                                         │ Amazon   │  │  Amazon          │
                                         │ S3       │  │  Rekognition     │
                                         │ photos-  │  │  (collection :   │
                                         │ etudiants│  │  etudiants-      │
                                         └──────────┘  │  collection)     │
                                                        └──────────────────┘
                                                                │ (4) faceId
                                                                ▼
┌──────────────┐                                    ┌──────────────────────┐
│  Enseignant  │                                    │  Amazon DynamoDB     │
│  (prise de   │                                    │  table : students    │
│   présence)  │                                    └──────────────────────┘
└──────┬───────┘
       │ (5) POST /presences
       │ { imageBase64, className, date }
       ▼
┌────────────────────────────┐
│  Lambda : SearchFacesByImage│
│  (Python 3.12, timeout 30s) │
└──┬─────────────┬────────────┘
   │             │
   │ (6) Scan    │ (7) search_faces_by_image()
   │ DynamoDB    │ Image = { Bytes: image_bytes }
   │ students    │ MaxFaces = 50
   │             │ FaceMatchThreshold = 90.0
   ▼             ▼
┌──────────┐  ┌───────────────────┐
│ DynamoDB │  │ Amazon Rekognition│
│ students │  │ FaceMatches[]     │
│ (liste   │  │ ExternalImageId   │
│ classe)  │  │ = studentId       │
└────┬─────┘  └────────┬──────────┘
     │                 │
     └────────┬─────────┘
              │ (8) Génération fiche (PRÉSENT / NON IDENTIFIÉ / ABSENT)
              ▼
    ┌──────────────────────────┐
    │  Amazon S3               │
    │  photos-presences/       │
    │  {className}/{date}/     │ ← archivage photo
    └──────────────────────────┘
              │ (9) put_item — 1 enregistrement par session
              ▼
    ┌────────────────────────────────────┐
    │  Amazon DynamoDB                   │
    │  table : presences                 │
    │  PK=presenceId                     │
    │  attendanceList: [                 │
    │    { studentId, status,            │
    │      confidence, corrected }       │
    │  ]                                 │
    │  status: PRÉSENT | ABSENT |        │
    │          NON IDENTIFIÉ             │
    └──────────────┬─────────────────────┘
                   │ (10) Réponse JSON via API Gateway
                   ▼
        ┌──────────────────────┐
        │   Front-End (Web)    │
        │  Affichage fiche     │
        │  Correction manuelle │
        │  Export PDF / CSV    │
        └──────────────────────┘
```

---

## Schéma des Tables DynamoDB

### Table `students`

| Attribut | Type | Description |
|---|---|---|
| `studentId` | String **(PK)** | Identifiant unique (UUID généré par Lambda) |
| `firstName` | String | Prénom |
| `lastName` | String | Nom de famille |
| `className` | String | Classe (ex : `Terminale-A`) |
| `photoS3Key` | String | Chemin S3 de la photo (ex : `photos-etudiants/<uuid>.jpg`) |
| `faceId` | String | FaceId retourné par Amazon Rekognition |
| `createdAt` | String | Date d'enregistrement (ISO 8601) |

### Table `presences`

Un seul enregistrement est créé **par session de présence** (PK = `presenceId`).
La liste de présence est stockée dans l'attribut `attendanceList` (List DynamoDB).

| Attribut | Type | Description |
|---|---|---|
| `presenceId` | String **(PK)** | Identifiant unique de la session (ex : `PRES_TerminaleA_2026-03-12`) |
| `date` | String | Date de la séance (`YYYY-MM-DD`) |
| `className` | String | Classe (ex : `Terminale-A`) |
| `teacherId` | String | Identifiant de l'enseignant (ex : `PROF001`) |
| `photoS3Key` | String | Chemin S3 de la photo de classe archivée |
| `createdDate` | String | Horodatage de création (ISO 8601) |
| `attendanceList` | List | Liste des présences par étudiant (voir ci-dessous) |

**Structure d'un élément de `attendanceList` :**

| Champ | Type | Valeurs possibles | Description |
|---|---|---|---|
| `studentId` | String | UUID | Identifiant de l'étudiant |
| `status` | String | `PRÉSENT` · `ABSENT` · `NON IDENTIFIÉ` | Statut de présence |
| `confidence` | Number | 0 – 100 | Score de similarité Rekognition (0 si ABSENT ou NON IDENTIFIÉ) |
| `corrected` | Boolean | `true` · `false` | `true` si le statut a été corrigé manuellement |

---

## Endpoints API Gateway (`presences-faciales-api`, stage `prod`)

| Méthode | Route | Lambda | Description |
|---|---|---|---|
| `POST` | `/students/index` | `IndexFaces` | Inscrire et indexer un étudiant |
| `POST` | `/presences` | `SearchFacesByImage` | Lancer une prise de présence |
| `GET` | `/presences` | `GetPresences` | Lister l'historique des présences (filtres `?className=`, `?startDate=`, `?endDate=`, `?studentId=`) |
| `GET` | `/presences/{presenceId}` | `GetPresences` | Détail d'une session de présence |
| `PATCH` | `/presences/{presenceId}` | `CorrectPresence` | Appliquer des corrections manuelles sur une fiche (UC-04c) |
| `GET` | `/students` | `ManageStudents` | Lister les étudiants (filtre `?className=`) |
| `GET` | `/students/{studentId}` | `ManageStudents` | Détail d'un étudiant |
| `DELETE` | `/students/{studentId}` | `ManageStudents` | Supprimer un étudiant |

---

## Règles Métier Importantes

| Règle | Description |
|---|---|
| **Seuil de confiance** | Un étudiant est marqué **PRÉSENT** si le score de similarité Rekognition est ≥ **90 %**. Un visage détecté dans l'image mais dont la similarité est inférieure au seuil est marqué **NON IDENTIFIÉ**. Un étudiant inscrit en classe sans aucun visage correspondant est marqué **ABSENT**. |
| **Résolution identité** | L'`ExternalImageId` stocké dans la collection Rekognition est égal au `studentId` DynamoDB. Aucune requête DynamoDB supplémentaire n'est nécessaire pour identifier un étudiant reconnu. |
| **Consentement RGPD** | Un étudiant ne peut être indexé dans la collection Rekognition que si son consentement explicite a été obtenu. ⚠️ Le schéma DynamoDB actuel (table `students`) ne contient pas de champ `consent_status` — le suivi du consentement doit être géré au niveau du processus d'inscription (vérification humaine) et pourra être ajouté comme attribut optionnel à la table `students`. |
| **Correction manuelle** | L'enseignant a toujours la possibilité de corriger le résultat automatique avant validation finale. |
| **Qualité photo** | La photo importée doit avoir une résolution minimale de 640 × 480 px et les visages doivent être bien éclairés et de face pour garantir un taux de reconnaissance ≥ 95 %. |
| **Droit à l'effacement** | La suppression d'un étudiant (`DELETE /students/{studentId}`) entraîne la suppression dans DynamoDB, dans la collection Rekognition (`delete_faces`) et dans S3 (`delete_object`). |

---

## Gestion des Erreurs

| Situation | Comportement du système |
|---|---|
| Aucun visage détecté dans la photo de classe | Rekognition lève `InvalidParameterException`. Lambda retourne HTTP 400 : `"Aucun visage détecté dans la photo fournie."` Tous les étudiants sont marqués ABSENT. |
| Photo d'étudiant sans visage détectable (IndexFaces) | `FaceRecords` vide. Lambda retourne HTTP 400 : `"Aucun visage détecté dans la photo."` |
| Classe introuvable dans DynamoDB | Lambda `SearchFacesByImage` retourne HTTP 404 : `"Aucun étudiant trouvé pour la classe : <className>"` |
| Champ manquant dans le corps de la requête | Lambda retourne HTTP 400 : `"Champ manquant : <nom_du_champ>"` |
| Erreur interne Lambda | Lambda retourne HTTP 500 avec le message d'erreur. CloudWatch enregistre le détail. |
| Timeout Lambda (> 30 s) | AWS interrompt l'exécution. CloudWatch enregistre l'erreur. |
| Identifiants CLI AWS expirés (session Learner Lab) | `ExpiredTokenException` dans les logs. Mettre à jour les identifiants via `aws configure` (voir section 13 du guide Membre A). |

---

## Références

| Document | Description |
|---|---|
| [`CAHIER_DES_CHARGES.md`](CAHIER_DES_CHARGES.md) | Exigences fonctionnelles et non fonctionnelles complètes |
| [`DIAGRAMME_CAS_UTILISATION.md`](DIAGRAMME_CAS_UTILISATION.md) | Diagrammes UML des cas d'utilisation |
| [`GUIDE_SETUP_AWS_MEMBRE_A.md`](GUIDE_SETUP_AWS_MEMBRE_A.md) | **Source de référence** — Configuration détaillée de l'infrastructure AWS et code des fonctions Lambda |
| [`REPARTITION_TACHES.md`](REPARTITION_TACHES.md) | Planning et répartition des tâches |
