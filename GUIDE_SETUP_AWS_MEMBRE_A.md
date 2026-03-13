# Guide de Configuration AWS — Membre A (Architecte Cloud)

Ce guide détaille **toutes les étapes à suivre après la création du compte AWS Academy** pour mettre en place l'infrastructure du projet de gestion des présences par reconnaissance faciale.

> **Prérequis :** Votre compte AWS Academy est créé et actif. Vous avez accès au **Learner Lab** (ou directement à la console AWS).

---

## Table des matières

1. [Accéder à l'environnement AWS Academy](#1-accéder-à-lenvironnement-aws-academy)
2. [Récupérer les identifiants AWS temporaires](#2-récupérer-les-identifiants-aws-temporaires)
3. [Configurer le bucket Amazon S3](#3-configurer-le-bucket-amazon-s3)
4. [Créer la collection Amazon Rekognition](#4-créer-la-collection-amazon-rekognition)
5. [Créer les tables Amazon DynamoDB](#5-créer-les-tables-amazon-dynamodb)
6. [Configurer le rôle IAM pour Lambda](#6-configurer-le-rôle-iam-pour-lambda)
    - [6.1 Créer le rôle IAM (hors AWS Academy)](#61-créer-le-rôle-iam-hors-aws-academy)
    - [6.2 Utiliser le rôle `LabRole` (AWS Academy)](#62-utiliser-le-rôle-labrole-aws-academy)
7. [Créer les fonctions AWS Lambda](#7-créer-les-fonctions-aws-lambda)
8. [Configurer Amazon Cognito](#8-configurer-amazon-cognito)
9. [Configurer Amazon API Gateway](#9-configurer-amazon-api-gateway)
10. [Checklist de validation finale](#10-checklist-de-validation-finale)
11. [Conventions de nommage des ressources](#11-conventions-de-nommage-des-ressources)
12. [Références utiles](#12-références-utiles)
13. [Gérer l'expiration des sessions Learner Lab](#13-gérer-lexpiration-des-sessions-learner-lab)
    - [13.6 Comment sauvegarder régulièrement votre travail](#136-comment-sauvegarder-régulièrement-votre-travail)

---

## 1. Accéder à l'environnement AWS Academy

### 1.1 Via AWS Academy Learner Lab

1. Connectez-vous sur le portail **AWS Academy** : [awsacademy.instructure.com](https://awsacademy.instructure.com)
2. Accédez à votre cours **AWS Academy Machine Learning Foundations**.
3. Ouvrez le **Learner Lab** et cliquez sur **Start Lab** (le bouton devient vert quand le lab est prêt, cela peut prendre 1–2 min).
4. Cliquez sur **AWS** (en haut à gauche) pour ouvrir la **console AWS** dans un nouvel onglet.

> ⚠️ **Important :** Les sessions Learner Lab expirent après quelques heures. Pensez à sauvegarder régulièrement votre travail. Les ressources créées (S3, DynamoDB, etc.) persistent entre les sessions, mais les identifiants temporaires changent à chaque démarrage. Consultez la [section 13](#13-gérer-lexpiration-des-sessions-learner-lab) pour la procédure complète à suivre lors de la reprise.

### 1.2 Choisir la région AWS

Toutes vos ressources doivent être créées dans la **même région** pour éviter des problèmes de communication entre services.

- Région recommandée : **`us-east-1` (US East - N. Virginia)**
- Vérifiez la région affichée en haut à droite de la console AWS et sélectionnez `us-east-1` si nécessaire.

---

## 2. Récupérer les identifiants AWS temporaires

Ces identifiants seront nécessaires pour utiliser le **CLI AWS** ou configurer le code Lambda.

### 2.1 Depuis le Learner Lab

1. Dans le Learner Lab, cliquez sur **AWS Details** (en haut à droite).
2. Notez les valeurs suivantes :
   - `AWS_ACCESS_KEY_ID`
   - `AWS_SECRET_ACCESS_KEY`
   - `AWS_SESSION_TOKEN`
3. Cliquez sur **Download PEM** si vous avez besoin du fichier de clé EC2.

### 2.2 Configurer le CLI AWS (optionnel mais recommandé)

Si vous avez installé **AWS CLI** sur votre machine locale :

```bash
aws configure
# AWS Access Key ID: <votre AWS_ACCESS_KEY_ID>
# AWS Secret Access Key: <votre AWS_SECRET_ACCESS_KEY>
# Default region name: us-east-1
# Default output format: json
```

Puis ajoutez le session token :

```bash
aws configure set aws_session_token <votre AWS_SESSION_TOKEN>
```

Testez la configuration :

```bash
aws sts get-caller-identity
```

---

## 3. Configurer le bucket Amazon S3

Le bucket S3 stockera les **photos et vidéos** importées par les enseignants pour la reconnaissance faciale.

### 3.1 Créer le bucket via la console

1. Dans la console AWS, recherchez **S3** dans la barre de recherche et cliquez dessus.
2. Cliquez sur **Create bucket**.
3. Renseignez les informations suivantes :
   - **Bucket name** : `presences-faciales-photos` *(doit être unique globalement — ajoutez un suffixe aléatoire si nécessaire, ex: `presences-faciales-photos-2026`)*
   - **AWS Region** : `US East (N. Virginia) us-east-1`
4. Dans la section **Block Public Access settings** : laissez **toutes les cases cochées** (accès public bloqué — les Lambdas accèdent via IAM, pas publiquement).
5. Dans la section **Default encryption** : activez **Server-side encryption with Amazon S3 managed keys (SSE-S3)**.
6. Cliquez sur **Create bucket**.

### 3.2 Créer les dossiers dans le bucket

1. Ouvrez le bucket créé.
2. Cliquez sur **Create folder** et créez les dossiers suivants :
   - `photos-etudiants/` — photos d'identité pour l'indexation
   - `photos-presences/` — photos/vidéos de classe pour la prise de présence

### 3.3 Créer le bucket via CLI (alternative)

```bash
aws s3api create-bucket \
  --bucket presences-faciales-photos-2026 \
  --region us-east-1

# Activer le chiffrement par défaut
aws s3api put-bucket-encryption \
  --bucket presences-faciales-photos-2026 \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "AES256"
      }
    }]
  }'
```

> 📝 **Notez le nom exact de votre bucket** — il sera utilisé dans le code Lambda.

---

## 4. Créer la collection Amazon Rekognition

La **collection Rekognition** est le conteneur qui stocke les vecteurs de caractéristiques des visages des étudiants.

### 4.1 Créer la collection via le CLI AWS

La console AWS ne permet pas de créer directement une collection Rekognition ; utilisez le **CLI** ou le **SDK Python** :

```bash
aws rekognition create-collection \
  --collection-id "etudiants-collection" \
  --region us-east-1
```

**Réponse attendue :**
```json
{
    "StatusCode": 200,
    "CollectionArn": "aws:rekognition:us-east-1:XXXXXXXXXXXX:collection/etudiants-collection",
    "FaceModelVersion": "7.0"
}
```

### 4.2 Vérifier la création de la collection

```bash
aws rekognition list-collections --region us-east-1
```

### 4.3 Créer la collection via Python (alternative)

```python
import boto3

rekognition = boto3.client('rekognition', region_name='us-east-1')

response = rekognition.create_collection(
    CollectionId='etudiants-collection'
)
print(f"Collection créée : {response['CollectionArn']}")
```

> 📝 **Notez le nom de la collection** (`etudiants-collection`) — il sera utilisé dans toutes les fonctions Lambda.

---

## 5. Créer les tables Amazon DynamoDB

Deux tables DynamoDB sont nécessaires : `students` et `presences`.

### 5.1 Table `students`

1. Dans la console AWS, recherchez **DynamoDB** et ouvrez-le.
2. Cliquez sur **Create table**.
3. Renseignez :
   - **Table name** : `students`
   - **Partition key** : `studentId` (type : **String**)
4. Laissez les autres paramètres par défaut (table class : DynamoDB Standard).
5. Cliquez sur **Create table**.

**Structure des attributs de la table `students` :**

| Attribut | Type | Description |
|---|---|---|
| `studentId` | String (PK) | Identifiant unique de l'étudiant (UUID) |
| `firstName` | String | Prénom |
| `lastName` | String | Nom de famille |
| `className` | String | Nom de la classe (ex: `Terminale-A`) |
| `photoS3Key` | String | Chemin de la photo dans S3 |
| `faceId` | String | Identifiant du visage dans la collection Rekognition |
| `createdAt` | String | Date d'enregistrement (ISO 8601) |

### 5.2 Table `presences`

1. Cliquez à nouveau sur **Create table**.
2. Renseignez :
   - **Table name** : `presences`
   - **Partition key** : `presenceId` (type : **String**)
   *(Pas de sort key — un seul enregistrement par session de présence)*
3. Cliquez sur **Create table**.

**Structure des attributs de la table `presences` :**

Un seul item DynamoDB est créé **par session de présence**. La liste des présences
est stockée dans l'attribut `attendanceList` (type List).

| Attribut | Type | Description |
|---|---|---|
| `presenceId` | String (PK) | Identifiant unique de la session (ex : `PRES_TerminaleA_2026-03-12`) |
| `date` | String | Date de la séance (`YYYY-MM-DD`) |
| `className` | String | Nom de la classe |
| `teacherId` | String | Identifiant de l'enseignant |
| `photoS3Key` | String | Chemin S3 de la photo de classe archivée |
| `createdDate` | String | Horodatage de création (ISO 8601) |
| `attendanceList` | List | Liste des présences (un objet par étudiant) |

**Structure d'un élément de `attendanceList` :**

| Champ | Type | Valeurs possibles | Description |
|---|---|---|---|
| `studentId` | String | UUID | Identifiant de l'étudiant |
| `status` | String | `PRÉSENT` · `ABSENT` · `NON IDENTIFIÉ` | Statut de présence |
| `confidence` | Number | 0 – 100 | Score de similarité Rekognition (0 si ABSENT ou NON IDENTIFIÉ) |
| `corrected` | Boolean | `true` · `false` | `true` si corrigé manuellement par l'enseignant |

### 5.3 Créer les tables via CLI (alternative)

```bash
# Créer la table students
aws dynamodb create-table \
  --table-name students \
  --attribute-definitions \
    AttributeName=studentId,AttributeType=S \
  --key-schema \
    AttributeName=studentId,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST \
  --region us-east-1

# Créer la table presences
aws dynamodb create-table \
  --table-name presences \
  --attribute-definitions \
    AttributeName=presenceId,AttributeType=S \
  --key-schema \
    AttributeName=presenceId,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST \
  --region us-east-1
```

---

## 6. Configurer le rôle IAM pour Lambda

Les fonctions Lambda ont besoin d'un **rôle IAM** avec les permissions d'accéder à S3, Rekognition et DynamoDB.

> ⚠️ **Important — Environnement AWS Academy / Vocareum :** Les comptes Learner Lab **ne permettent pas** de créer de nouveaux rôles IAM (l'action `iam:CreateRole` est bloquée). **Ne suivez pas la procédure de création de rôle ci-dessous.** Passez directement à la [section 6.2](#62-utiliser-le-rôle-labrole-aws-academy) pour utiliser le rôle `LabRole` déjà disponible dans votre environnement.

### 6.1 Créer le rôle IAM (hors AWS Academy)

Si vous disposez d'un compte AWS standard (avec les permissions IAM complètes) :

1. Dans la console AWS, recherchez **IAM** et ouvrez-le.
2. Dans le menu gauche, cliquez sur **Roles** → **Create role**.
3. Sélectionnez **AWS service** → **Lambda** → **Next**.
4. Recherchez et cochez la politique **AWSLambdaBasicExecutionRole** (pour les logs CloudWatch).
5. Cliquez sur **Next**, donnez un nom au rôle : `lambda-presences-faciales-role`.
6. Cliquez sur **Create role**.
7. Ouvrez le rôle créé, puis dans l'onglet **Permissions**, cliquez sur **Add permissions** → **Create inline policy**.
8. Passez en mode **JSON** et collez la politique suivante :

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "S3Access",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::presences-faciales-photos-2026",
        "arn:aws:s3:::presences-faciales-photos-2026/*"
      ]
    },
    {
      "Sid": "RekognitionAccess",
      "Effect": "Allow",
      "Action": [
        "rekognition:IndexFaces",
        "rekognition:SearchFacesByImage",
        "rekognition:DeleteFaces",
        "rekognition:ListFaces",
        "rekognition:DetectFaces"
      ],
      "Resource": "arn:aws:rekognition:us-east-1:*:collection/etudiants-collection"
    },
    {
      "Sid": "DynamoDBAccess",
      "Effect": "Allow",
      "Action": [
        "dynamodb:PutItem",
        "dynamodb:GetItem",
        "dynamodb:UpdateItem",
        "dynamodb:DeleteItem",
        "dynamodb:Scan",
        "dynamodb:Query"
      ],
      "Resource": [
        "arn:aws:dynamodb:us-east-1:*:table/students",
        "arn:aws:dynamodb:us-east-1:*:table/presences"
      ]
    }
  ]
}
```

9. Donnez un nom à la politique : `lambda-presences-faciales-policy`.
10. Cliquez sur **Create policy**.

> ⚠️ **Remplacez** `presences-faciales-photos-2026` par le nom exact de votre bucket S3.

---

### 6.2 Utiliser le rôle `LabRole` (AWS Academy / Vocareum)

Dans un **Learner Lab AWS Academy**, un rôle IAM nommé **`LabRole`** est pré-créé automatiquement par Vocareum. Il dispose déjà des permissions nécessaires pour utiliser S3, Rekognition, DynamoDB et CloudWatch Logs. **Vous n'avez rien à créer.**

#### Pourquoi ne peut-on pas créer un rôle ?

Les Learner Labs imposent des restrictions de sécurité sur la gestion des identités. L'action `iam:CreateRole` est volontairement désactivée pour tous les utilisateurs du lab. C'est une contrainte normale de l'environnement.

#### Comment récupérer l'ARN du `LabRole`

**Option A — Via la console AWS IAM :**

1. Dans la console AWS, ouvrez **IAM**.
2. Dans le menu gauche, cliquez sur **Roles**.
3. Recherchez `LabRole` dans la barre de recherche.
4. Cliquez sur le rôle `LabRole` pour afficher ses détails.
5. Copiez l'**ARN** affiché (format : `arn:aws:iam::<account-id>:role/LabRole`).

**Option B — Via le CLI AWS :**

```bash
aws iam get-role --role-name LabRole --query 'Role.Arn' --output text
```

> 💡 **Lors de la création de chaque fonction Lambda** (section 7), sélectionnez ce rôle `LabRole` comme **Execution role**. Aucune autre configuration IAM n'est nécessaire.

---

## 7. Créer les fonctions AWS Lambda

### 7.1 Fonction `IndexFaces` — Indexation d'un étudiant

Cette fonction indexe la photo d'un étudiant dans la collection Rekognition et l'enregistre dans DynamoDB.

**Créer la fonction Lambda :**

1. Dans la console AWS, recherchez **Lambda** et ouvrez-le.
2. Cliquez sur **Create function**.
3. Sélectionnez **Author from scratch**.
4. Renseignez :
   - **Function name** : `IndexFaces`
   - **Runtime** : `Python 3.12`
   - **Execution role** : *Use an existing role* → sélectionnez `LabRole` (AWS Academy) ou `lambda-presences-faciales-role` (compte AWS standard)
5. Cliquez sur **Create function**.
6. Dans l'éditeur de code, remplacez le contenu de `lambda_function.py` par le code suivant, puis cliquez sur **Deploy** :

```python
import base64
import json
import boto3
import uuid
from datetime import datetime, timezone

# Clients AWS
s3 = boto3.client('s3', region_name='us-east-1')
rekognition = boto3.client('rekognition', region_name='us-east-1')
dynamodb = boto3.resource('dynamodb', region_name='us-east-1')

BUCKET_NAME = 'presences-faciales-photos-2026'   # Remplacez par votre nom de bucket
COLLECTION_ID = 'etudiants-collection'
TABLE_STUDENTS = dynamodb.Table('students')


def lambda_handler(event, context):
    """
    Indexe un étudiant : upload de sa photo vers S3, indexation dans
    Rekognition et enregistrement dans DynamoDB.

    Corps JSON attendu :
    {
        "firstName": "Alice",
        "lastName": "Dupont",
        "className": "Terminale-A",
        "imageBase64": "<image encodée en base64>"
    }
    """
    try:
        body = json.loads(event.get('body', '{}'))
        first_name = body['firstName']
        last_name = body['lastName']
        class_name = body['className']
        image_base64 = body['imageBase64']

        # Générer un identifiant unique pour l'étudiant
        student_id = str(uuid.uuid4())
        s3_key = f"photos-etudiants/{student_id}.jpg"

        # Décoder et uploader la photo vers S3
        image_bytes = base64.b64decode(image_base64)
        s3.put_object(
            Bucket=BUCKET_NAME,
            Key=s3_key,
            Body=image_bytes,
            ContentType='image/jpeg'
        )

        # Indexer le visage dans la collection Rekognition
        rekognition_response = rekognition.index_faces(
            CollectionId=COLLECTION_ID,
            Image={'S3Object': {'Bucket': BUCKET_NAME, 'Name': s3_key}},
            ExternalImageId=student_id,
            DetectionAttributes=['DEFAULT'],
            MaxFaces=1,
            QualityFilter='AUTO'
        )

        face_records = rekognition_response.get('FaceRecords', [])
        if not face_records:
            return {
                'statusCode': 400,
                'headers': {'Access-Control-Allow-Origin': '*'},
                'body': json.dumps({'error': 'Aucun visage détecté dans la photo.'})
            }

        face_id = face_records[0]['Face']['FaceId']

        # Enregistrer l'étudiant dans DynamoDB
        TABLE_STUDENTS.put_item(Item={
            'studentId': student_id,
            'firstName': first_name,
            'lastName': last_name,
            'className': class_name,
            'photoS3Key': s3_key,
            'faceId': face_id,
            'createdAt': datetime.now(timezone.utc).isoformat()
        })

        return {
            'statusCode': 200,
            'headers': {'Access-Control-Allow-Origin': '*'},
            'body': json.dumps({
                'message': 'Étudiant indexé avec succès.',
                'studentId': student_id,
                'faceId': face_id
            })
        }

    except KeyError as e:
        return {
            'statusCode': 400,
            'headers': {'Access-Control-Allow-Origin': '*'},
            'body': json.dumps({'error': f'Champ manquant : {str(e)}'})
        }
    except Exception as e:
        return {
            'statusCode': 500,
            'headers': {'Access-Control-Allow-Origin': '*'},
            'body': json.dumps({'error': str(e)})
        }
```

### 7.2 Fonction `SearchFacesByImage` — Prise de présence automatique

Cette fonction analyse une photo de classe, identifie les étudiants présents et génère la fiche de présence dans DynamoDB.

**Créer la fonction :**

1. Répétez les étapes 1–5 de la section 7.1 avec :
   - **Function name** : `SearchFacesByImage`
   - Même rôle IAM : `LabRole` (AWS Academy) ou `lambda-presences-faciales-role` (compte AWS standard)
2. Collez le code suivant et cliquez sur **Deploy** :

```python
import base64
import json
import boto3
import uuid
from datetime import datetime, timezone

# Clients AWS
s3 = boto3.client('s3', region_name='us-east-1')
rekognition = boto3.client('rekognition', region_name='us-east-1')
dynamodb = boto3.resource('dynamodb', region_name='us-east-1')

BUCKET_NAME = 'presences-faciales-photos-2026'   # Remplacez par votre nom de bucket
COLLECTION_ID = 'etudiants-collection'
TABLE_STUDENTS = dynamodb.Table('students')
TABLE_PRESENCES = dynamodb.Table('presences')

SIMILARITY_THRESHOLD = 90.0  # Seuil de similarité pour le statut PRÉSENT (%)


def lambda_handler(event, context):
    """
    Prise de présence automatique à partir d'une photo de classe.

    Corps JSON attendu :
    {
        "imageBase64": "<photo de classe encodée en base64>",
        "className": "Terminale-A",
        "teacherId": "PROF001",
        "date": "2026-03-11"
    }

    Statuts possibles dans attendanceList :
      - "PRÉSENT"       : étudiant reconnu avec similarity >= SIMILARITY_THRESHOLD
      - "NON IDENTIFIÉ" : visage détecté dans la photo mais non reconnu
      - "ABSENT"        : étudiant inscrit dans la classe, aucun visage correspondant
    """
    try:
        body = json.loads(event.get('body', '{}'))
        image_base64 = body['imageBase64']
        class_name = body['className']
        teacher_id = body.get('teacherId', 'UNKNOWN')
        date = body.get('date', datetime.now(timezone.utc).strftime('%Y-%m-%d'))

        # Décoder la photo de classe
        image_bytes = base64.b64decode(image_base64)

        # Récupérer tous les étudiants de la classe
        scan_response = TABLE_STUDENTS.scan(
            FilterExpression=boto3.dynamodb.conditions.Attr('className').eq(class_name)
        )
        all_students = {s['studentId']: s for s in scan_response.get('Items', [])}

        if not all_students:
            return {
                'statusCode': 404,
                'headers': {'Access-Control-Allow-Origin': '*'},
                'body': json.dumps({'error': f'Aucun étudiant trouvé pour la classe : {class_name}'})
            }

        # --- ÉTAPE A : Détecter tous les visages dans l'image ---
        detect_response = rekognition.detect_faces(
            Image={'Bytes': image_bytes}
        )
        total_detected = len(detect_response.get('FaceDetails', []))

        # --- ÉTAPE B : Rechercher les correspondances dans la collection ---
        search_response = rekognition.search_faces_by_image(
            CollectionId=COLLECTION_ID,
            Image={'Bytes': image_bytes},
            MaxFaces=50,
            FaceMatchThreshold=SIMILARITY_THRESHOLD
        )

        # Construire le dictionnaire studentId → confidence pour les reconnus
        # (on garde uniquement les matches dont l'ExternalImageId correspond
        #  à un étudiant de la classe cible)
        recognized = {}   # { studentId: confidence }
        for match in search_response.get('FaceMatches', []):
            student_id = match['Face']['ExternalImageId']
            if student_id in all_students:          # ignorer les visages hors-classe
                similarity = round(match['Similarity'], 1)
                recognized[student_id] = similarity

        # --- ÉTAPE C : Construire l'attendanceList ---
        attendance_list = []

        # Étudiants inscrits dans la classe
        for student_id, student in all_students.items():
            if student_id in recognized:
                status = 'PRÉSENT'
                confidence = recognized[student_id]
            else:
                status = 'ABSENT'
                confidence = 0
            attendance_list.append({
                'studentId': student_id,
                'status': status,
                'confidence': confidence,
                'corrected': False
            })

        # Visages détectés dans la photo mais non reconnus dans la collection
        # (total détectés − nombre de matchs retenus dans la classe)
        unidentified_count = max(0, total_detected - len(recognized))
        for i in range(unidentified_count):
            # Identifiant unique par session pour éviter les conflits
            unknown_id = f'UNKNOWN_{presence_id}_{i + 1}'
            attendance_list.append({
                'studentId': unknown_id,
                'status': 'NON IDENTIFIÉ',
                'confidence': 0,
                'corrected': False
            })

        # Compter les statuts
        present_count = sum(1 for a in attendance_list if a['status'] == 'PRÉSENT')
        absent_count = sum(1 for a in attendance_list if a['status'] == 'ABSENT')

        # --- Archiver la photo dans S3 ---
        presence_id = f"PRES_{class_name}_{date}"
        s3_key = f"photos-presences/{class_name}/{date}/{str(uuid.uuid4())}.jpg"
        s3.put_object(
            Bucket=BUCKET_NAME,
            Key=s3_key,
            Body=image_bytes,
            ContentType='image/jpeg'
        )

        # --- Enregistrer la fiche dans DynamoDB (un seul item par session) ---
        TABLE_PRESENCES.put_item(Item={
            'presenceId': presence_id,
            'date': date,
            'className': class_name,
            'teacherId': teacher_id,
            'photoS3Key': s3_key,
            'attendanceList': attendance_list,
            'createdDate': datetime.now(timezone.utc).isoformat()
        })

        # Construire la réponse enrichie pour le front-end
        presences_response = []
        for entry in attendance_list:
            if entry['status'] == 'NON IDENTIFIÉ':
                presences_response.append({
                    'studentId': entry['studentId'],
                    'firstName': '—',
                    'lastName': 'NON IDENTIFIÉ',
                    'status': entry['status'],
                    'confidence': entry['confidence']
                })
            else:
                student = all_students.get(entry['studentId'], {})
                presences_response.append({
                    'studentId': entry['studentId'],
                    'firstName': student.get('firstName', '?'),
                    'lastName': student.get('lastName', '?'),
                    'status': entry['status'],
                    'confidence': entry['confidence']
                })

        return {
            'statusCode': 200,
            'headers': {'Access-Control-Allow-Origin': '*'},
            'body': json.dumps({
                'presenceId': presence_id,
                'className': class_name,
                'date': date,
                'totalStudents': len(all_students),
                'presentCount': present_count,
                'absentCount': absent_count,
                'unidentifiedCount': unidentified_count,
                'presences': presences_response
            })
        }

    except rekognition.exceptions.InvalidParameterException:
        return {
            'statusCode': 400,
            'headers': {'Access-Control-Allow-Origin': '*'},
            'body': json.dumps({'error': 'Aucun visage détecté dans la photo fournie.'})
        }
    except KeyError as e:
        return {
            'statusCode': 400,
            'headers': {'Access-Control-Allow-Origin': '*'},
            'body': json.dumps({'error': f'Champ manquant : {str(e)}'})
        }
    except Exception as e:
        return {
            'statusCode': 500,
            'headers': {'Access-Control-Allow-Origin': '*'},
            'body': json.dumps({'error': str(e)})
        }
```

### 7.3 Fonction `ManageStudents` — CRUD des étudiants

**Créer la fonction :**

1. Répétez les étapes avec :
   - **Function name** : `ManageStudents`
   - Même rôle IAM : `LabRole` (AWS Academy) ou `lambda-presences-faciales-role` (compte AWS standard)
2. Collez le code suivant et cliquez sur **Deploy** :

```python
import json
import boto3
from boto3.dynamodb.conditions import Attr

dynamodb = boto3.resource('dynamodb', region_name='us-east-1')
rekognition = boto3.client('rekognition', region_name='us-east-1')
s3 = boto3.client('s3', region_name='us-east-1')

TABLE_STUDENTS = dynamodb.Table('students')
COLLECTION_ID = 'etudiants-collection'
BUCKET_NAME = 'presences-faciales-photos-2026'   # Remplacez par votre nom de bucket


def lambda_handler(event, context):
    """
    CRUD pour la gestion des étudiants.
    Méthodes HTTP supportées :
      GET    /students?className=Terminale-A  → liste des étudiants d'une classe
      GET    /students/{studentId}            → détail d'un étudiant
      DELETE /students/{studentId}            → suppression d'un étudiant
    """
    http_method = event.get('httpMethod', 'GET')
    path_params = event.get('pathParameters') or {}
    query_params = event.get('queryStringParameters') or {}

    try:
        if http_method == 'GET':
            student_id = path_params.get('studentId')
            if student_id:
                # Récupérer un étudiant par son ID
                response = TABLE_STUDENTS.get_item(Key={'studentId': student_id})
                item = response.get('Item')
                if not item:
                    return _response(404, {'error': 'Étudiant non trouvé.'})
                return _response(200, item)
            else:
                # Lister les étudiants (optionnellement filtré par classe)
                class_name = query_params.get('className')
                if class_name:
                    response = TABLE_STUDENTS.scan(
                        FilterExpression=Attr('className').eq(class_name)
                    )
                else:
                    response = TABLE_STUDENTS.scan()
                return _response(200, {'students': response.get('Items', [])})

        elif http_method == 'DELETE':
            student_id = path_params.get('studentId')
            if not student_id:
                return _response(400, {'error': 'studentId requis.'})

            # Récupérer l'étudiant pour obtenir son faceId et son S3 key
            response = TABLE_STUDENTS.get_item(Key={'studentId': student_id})
            item = response.get('Item')
            if not item:
                return _response(404, {'error': 'Étudiant non trouvé.'})

            # Supprimer le visage de la collection Rekognition
            if 'faceId' in item:
                rekognition.delete_faces(
                    CollectionId=COLLECTION_ID,
                    FaceIds=[item['faceId']]
                )

            # Supprimer la photo de S3
            if 'photoS3Key' in item:
                s3.delete_object(Bucket=BUCKET_NAME, Key=item['photoS3Key'])

            # Supprimer l'enregistrement DynamoDB
            TABLE_STUDENTS.delete_item(Key={'studentId': student_id})

            return _response(200, {'message': f'Étudiant {student_id} supprimé avec succès.'})

        else:
            return _response(405, {'error': f'Méthode HTTP non supportée : {http_method}'})

    except Exception as e:
        return _response(500, {'error': str(e)})


def _response(status_code, body):
    return {
        'statusCode': status_code,
        'headers': {'Access-Control-Allow-Origin': '*'},
        'body': json.dumps(body, default=str)
    }
```

### 7.4 Fonction `GetPresences` — Consultation de l'historique (UC-05)

Cette fonction permet de consulter l'historique des présences stocké dans la table DynamoDB `presences`, avec des filtres optionnels par classe, par période ou par identifiant de session.

**Créer la fonction :**

1. Répétez les étapes 1–5 de la section 7.1 avec :
   - **Function name** : `GetPresences`
   - Même rôle IAM : `LabRole` (AWS Academy) ou `lambda-presences-faciales-role` (compte AWS standard)
2. Collez le code suivant et cliquez sur **Deploy** :

```python
import json
import boto3
from boto3.dynamodb.conditions import Attr

dynamodb = boto3.resource('dynamodb', region_name='us-east-1')

TABLE_PRESENCES = dynamodb.Table('presences')
TABLE_STUDENTS = dynamodb.Table('students')


def lambda_handler(event, context):
    """
    Consultation de l'historique des présences (UC-05).
    Méthodes HTTP supportées :
      GET /presences                          → liste toutes les sessions
      GET /presences/{presenceId}             → détail d'une session
      GET /presences?className=Terminale-A    → filtre par classe
      GET /presences?startDate=2026-03-01&endDate=2026-03-31  → filtre par période
      GET /presences?studentId=<uuid>         → sessions où l'étudiant est présent
    """
    path_params = event.get('pathParameters') or {}
    query_params = event.get('queryStringParameters') or {}

    try:
        presence_id = path_params.get('presenceId')

        if presence_id:
            # Récupérer une session de présence par son ID
            response = TABLE_PRESENCES.get_item(Key={'presenceId': presence_id})
            item = response.get('Item')
            if not item:
                return _response(404, {'error': 'Session de présence non trouvée.'})
            return _response(200, item)

        # Construire les filtres pour le scan DynamoDB
        filter_expr = None
        class_name = query_params.get('className')
        start_date = query_params.get('startDate')
        end_date = query_params.get('endDate')
        student_id = query_params.get('studentId')

        if class_name:
            filter_expr = _and(filter_expr, Attr('className').eq(class_name))

        if start_date:
            filter_expr = _and(filter_expr, Attr('date').gte(start_date))

        if end_date:
            filter_expr = _and(filter_expr, Attr('date').lte(end_date))

        # Lancer le scan avec ou sans filtre
        if filter_expr is not None:
            response = TABLE_PRESENCES.scan(FilterExpression=filter_expr)
        else:
            response = TABLE_PRESENCES.scan()

        items = response.get('Items', [])

        # Filtre supplémentaire côté Python pour recherche par étudiant
        if student_id:
            items = [
                item for item in items
                if any(
                    entry.get('studentId') == student_id and entry.get('status') == 'PRÉSENT'
                    for entry in item.get('attendanceList', [])
                )
            ]

        # Trier les résultats par date décroissante
        items.sort(key=lambda x: x.get('date', ''), reverse=True)

        return _response(200, {'presences': items, 'count': len(items)})

    except Exception as e:
        return _response(500, {'error': str(e)})


def _and(existing, new_condition):
    """Combine deux conditions DynamoDB avec un opérateur AND."""
    if existing is None:
        return new_condition
    return existing & new_condition


def _response(status_code, body):
    return {
        'statusCode': status_code,
        'headers': {'Access-Control-Allow-Origin': '*'},
        'body': json.dumps(body, default=str)
    }
```

---

### 7.5 Fonction `CorrectPresence` — Correction Manuelle et Validation (UC-04c / UC-04d)

Cette fonction applique les corrections manuelles de l'enseignant sur une fiche de présence existante dans la table DynamoDB `presences`. Elle met à jour les statuts des étudiants dans `attendanceList` et positionne le champ `corrected = true` pour chaque entrée modifiée.

**Créer la fonction :**

1. Répétez les étapes 1–5 de la section 7.1 avec :
   - **Function name** : `CorrectPresence`
   - Même rôle IAM : `LabRole` (AWS Academy) ou `lambda-presences-faciales-role` (compte AWS standard)
2. Collez le code suivant et cliquez sur **Deploy** :

```python
import json
import boto3
from datetime import datetime, timezone

dynamodb = boto3.resource('dynamodb', region_name='us-east-1')

TABLE_PRESENCES = dynamodb.Table('presences')

# Valeurs de statut autorisées
VALID_STATUSES = {'PRÉSENT', 'ABSENT', 'NON IDENTIFIÉ'}


def lambda_handler(event, context):
    """
    Correction manuelle d'une fiche de présence (UC-04c / UC-04d).
    Méthode HTTP supportée :
      PATCH /presences/{presenceId}

    Corps JSON attendu :
    {
        "corrections": [
            { "studentId": "uuid1", "newStatus": "ABSENT" },
            { "studentId": "uuid4", "newStatus": "PRÉSENT" }
        ]
    }
    Chaque objet de la liste "corrections" doit contenir :
      - studentId  : identifiant de l'étudiant à corriger
      - newStatus  : nouveau statut ("PRÉSENT", "ABSENT" ou "NON IDENTIFIÉ")
    """
    path_params = event.get('pathParameters') or {}
    presence_id = path_params.get('presenceId')

    if not presence_id:
        return _response(400, {'error': 'presenceId requis dans le chemin de la requête.'})

    try:
        body = json.loads(event.get('body', '{}'))
        corrections = body.get('corrections', [])

        if not isinstance(corrections, list) or len(corrections) == 0:
            return _response(400, {'error': 'Le champ "corrections" doit être une liste non vide.'})

        # Valider le format de chaque correction
        for correction in corrections:
            if 'studentId' not in correction or 'newStatus' not in correction:
                return _response(400, {
                    'error': 'Chaque correction doit contenir "studentId" et "newStatus".'
                })
            if correction['newStatus'] not in VALID_STATUSES:
                return _response(400, {
                    'error': f"Statut invalide : \"{correction['newStatus']}\". "
                             f"Valeurs autorisées : {sorted(VALID_STATUSES)}"
                })

        # Récupérer la fiche de présence existante
        response = TABLE_PRESENCES.get_item(Key={'presenceId': presence_id})
        item = response.get('Item')
        if not item:
            return _response(404, {'error': f'Session de présence non trouvée : {presence_id}'})

        # Construire un index des corrections par studentId
        corrections_map = {c['studentId']: c for c in corrections}

        # Appliquer les corrections sur attendanceList
        attendance_list = item.get('attendanceList', [])
        corrected_count = 0
        not_found_ids = list(corrections_map.keys())

        for entry in attendance_list:
            student_id = entry.get('studentId')
            if student_id in corrections_map:
                correction = corrections_map[student_id]
                new_status = correction['newStatus']

                entry['status'] = new_status
                # Réinitialiser la confidence à 0 pour ABSENT/NON IDENTIFIÉ ;
                # conserver la valeur existante si le statut est corrigé en PRÉSENT
                # (SearchFacesByImage a déjà stocké le score de similarité Rekognition).
                entry['confidence'] = 0 if new_status in ('ABSENT', 'NON IDENTIFIÉ') else entry.get('confidence') or 0
                entry['corrected'] = True

                corrected_count += 1
                not_found_ids.remove(student_id)

        # Sauvegarder la fiche mise à jour même si certains studentId n'ont pas été trouvés
        item['attendanceList'] = attendance_list
        item['lastCorrectedAt'] = datetime.now(timezone.utc).isoformat()
        TABLE_PRESENCES.put_item(Item=item)

        response_body = {
            'message': f'{corrected_count} correction(s) appliquée(s) avec succès.',
            'presenceId': presence_id,
            'correctedCount': corrected_count
        }
        if not_found_ids:
            response_body['warning'] = (
                f'Identifiants non trouvés dans la fiche (ignorés) : {not_found_ids}'
            )

        return _response(200, response_body)

    except KeyError as e:
        return _response(400, {'error': f'Champ manquant : {str(e)}'})
    except Exception as e:
        return _response(500, {'error': str(e)})


def _response(status_code, body):
    return {
        'statusCode': status_code,
        'headers': {'Access-Control-Allow-Origin': '*'},
        'body': json.dumps(body, default=str)
    }
```

---

### 7.6 Configurer les variables d'environnement Lambda

Pour chaque fonction Lambda, définissez des variables d'environnement afin d'éviter les valeurs codées en dur :

1. Ouvrez la fonction Lambda.
2. Onglet **Configuration** → **Environment variables** → **Edit**.
3. Ajoutez :
   - `BUCKET_NAME` : `presences-faciales-photos-2026`
   - `COLLECTION_ID` : `etudiants-collection`
   - `REGION` : `us-east-1`
4. Cliquez sur **Save**.

> 💡 Mettez à jour le code Lambda pour lire ces variables via `os.environ['BUCKET_NAME']` au lieu des valeurs codées en dur.

### 7.7 Configurer le timeout Lambda

Les appels à Rekognition peuvent prendre plusieurs secondes. Augmentez le timeout :

1. Onglet **Configuration** → **General configuration** → **Edit**.
2. **Timeout** : `30` secondes.
3. **Memory** : `256 MB`.
4. Cliquez sur **Save**.

---

## 8. Configurer Amazon Cognito

Cognito gère l'**authentification** des enseignants et administrateurs.

### 8.1 Créer le User Pool

1. Dans la console AWS, recherchez **Cognito** et ouvrez-le.
2. Cliquez sur **Create user pool**.
3. Étape **Configure sign-in experience** :
   - **Sign-in options** : cochez **Email**
   - Cliquez sur **Next**
4. Étape **Configure security requirements** :
   - **Password policy** : laissez les paramètres par défaut (min 8 caractères)
   - **MFA** : sélectionnez **No MFA** (pour simplifier dans le cadre du projet)
   - Cliquez sur **Next**
5. Étape **Configure sign-up experience** :
   - **Self-registration** : désactivez (les comptes seront créés par l'administrateur)
   - Cliquez sur **Next**
6. Étape **Configure message delivery** :
   - **Email provider** : sélectionnez **Send email with Cognito** (pas besoin de SES pour le projet)
   - Cliquez sur **Next**
7. Étape **Integrate your app** :
   - **User pool name** : `presences-faciales-userpool`
   - **App client name** : `presences-faciales-app`
   - **Client secret** : désactivez (pas nécessaire pour une app web front-end)
   - Cliquez sur **Next**
8. Vérifiez le récapitulatif et cliquez sur **Create user pool**.

### 8.2 Récupérer les identifiants Cognito

Après la création :

1. Notez le **User pool ID** (format : `us-east-1_XXXXXXXXX`).
2. Dans **App clients**, notez le **Client ID**.

Ces deux valeurs seront nécessaires pour configurer le front-end (Membre B).

### 8.3 Créer un utilisateur administrateur de test

1. Dans le User Pool, onglet **Users** → **Create user**.
2. Renseignez :
   - **Email** : adresse e-mail de test
   - **Temporary password** : un mot de passe temporaire
3. Cliquez sur **Create user**.

---

## 9. Configurer Amazon API Gateway

API Gateway expose les fonctions Lambda en tant qu'**endpoints HTTP** accessibles depuis le front-end.

### 9.1 Créer l'API REST

1. Dans la console AWS, recherchez **API Gateway** et ouvrez-le.
2. Cliquez sur **Create API** → **REST API** → **Build**.
3. Sélectionnez **New API**.
4. **API name** : `presences-faciales-api`
5. Cliquez sur **Create API**.

### 9.2 Créer les routes

**Route POST /students/index (IndexFaces)**

1. Cliquez sur **Create Resource** → nom : `students`, path : `/students`.
2. Sur la ressource `/students`, cliquez sur **Create Resource** → nom : `index`, path : `/index`.
3. Sur `/students/index`, cliquez sur **Create Method** → **POST**.
4. **Integration type** : Lambda Function
5. **Lambda function** : `IndexFaces`
6. Cliquez sur **Save**.

**Route POST /presences/search (SearchFacesByImage)**

1. Cliquez sur **Create Resource** → nom : `presences`, path : `/presences`.
2. Sur `/presences`, créez une méthode **POST**.
3. **Lambda function** : `SearchFacesByImage`
4. Cliquez sur **Save**.

**Route GET /presences (GetPresences — liste et filtres UC-05)**

1. Sur la ressource `/presences` (créée précédemment), créez une méthode **GET**.
2. **Integration type** : Lambda Function
3. **Lambda function** : `GetPresences`
4. Cliquez sur **Save**.

**Route GET /presences/{presenceId} (GetPresences — détail d'une session)**

1. Sur `/presences`, créez une ressource `{presenceId}`.
2. Sur `{presenceId}`, créez une méthode **GET**.
3. **Lambda function** : `GetPresences`
4. Cliquez sur **Save**.

**Route PATCH /presences/{presenceId} (CorrectPresence — UC-04c)**

1. Sur la ressource `{presenceId}` (créée à l'étape précédente), créez une méthode **PATCH**.
2. **Integration type** : Lambda Function
3. **Lambda function** : `CorrectPresence`
4. Cliquez sur **Save**.

**Route GET /students (ManageStudents — liste)**

1. Sur la ressource `/students`, créez une méthode **GET**.
2. **Lambda function** : `ManageStudents`
3. Cliquez sur **Save**.

**Route DELETE /students/{studentId} (ManageStudents — suppression)**

1. Sur `/students`, créez une ressource `{studentId}`.
2. Sur `{studentId}`, créez une méthode **DELETE**.
3. **Lambda function** : `ManageStudents`
4. Cliquez sur **Save**.

### 9.3 Activer CORS

Pour chaque ressource créée :

1. Sélectionnez la ressource.
2. Cliquez sur **Actions** → **Enable CORS**.
3. Laissez les paramètres par défaut et cliquez sur **Enable CORS and replace existing CORS headers**.

### 9.4 Déployer l'API

1. Cliquez sur **Deploy API** (bouton en haut ou dans Actions).
2. **Deployment stage** : créez un nouveau stage nommé `prod`.
3. Cliquez sur **Deploy**.
4. Notez l'**Invoke URL** (format : `https://XXXXXXXXXX.execute-api.us-east-1.amazonaws.com/prod`).

> 📝 **Communiquez cette URL à Membre B** pour qu'il puisse l'utiliser dans le front-end.

---

## 10. Checklist de validation finale

Après avoir suivi toutes les étapes, vérifiez chaque point :

### Ressources AWS créées

- [ ] Bucket S3 `presences-faciales-photos-2026` créé avec les dossiers `photos-etudiants/` et `photos-presences/`
- [ ] Collection Rekognition `etudiants-collection` créée
- [ ] Table DynamoDB `students` créée avec la bonne clé de partition (`studentId`)
- [ ] Table DynamoDB `presences` créée avec la bonne clé de partition (`presenceId`) — sans clé de tri
- [ ] Rôle IAM `LabRole` (AWS Academy) ou `lambda-presences-faciales-role` (compte AWS standard) sélectionné pour les fonctions Lambda
- [ ] Fonction Lambda `IndexFaces` déployée (Python 3.12, timeout 30s)
- [ ] Fonction Lambda `SearchFacesByImage` déployée (Python 3.12, timeout 30s)
- [ ] Fonction Lambda `ManageStudents` déployée (Python 3.12, timeout 30s)
- [ ] Fonction Lambda `GetPresences` déployée (Python 3.12, timeout 30s)
- [ ] Fonction Lambda `CorrectPresence` déployée (Python 3.12, timeout 30s)
- [ ] User Pool Cognito `presences-faciales-userpool` créé
- [ ] App Client Cognito configuré
- [ ] API Gateway `presences-faciales-api` déployée en stage `prod`

### Tests fonctionnels

- [ ] **Test IndexFaces** : indexer un étudiant de test via la console Lambda (bouton **Test**, utiliser un JSON de test)
- [ ] **Test DynamoDB** : vérifier que l'étudiant apparaît bien dans la table `students`
- [ ] **Test S3** : vérifier que la photo est bien uploadée dans `photos-etudiants/`
- [ ] **Test Rekognition** : vérifier avec `aws rekognition list-faces --collection-id etudiants-collection` que le visage est indexé
- [ ] **Test SearchFacesByImage** : tester la prise de présence avec une photo de test (l'étudiant reconnu doit apparaître avec le statut `PRÉSENT` dans `attendanceList`)
- [ ] **Test GetPresences** : envoyer une requête GET vers `<Invoke URL>/presences` et vérifier que les sessions de présence sont retournées ; tester les filtres `?className=`, `?startDate=`, `?endDate=` et `?studentId=`
- [ ] **Test CorrectPresence** : envoyer une requête PATCH vers `<Invoke URL>/presences/{presenceId}` avec un corps `{ "corrections": [{ "studentId": "...", "newStatus": "ABSENT" }] }` et vérifier que le champ `corrected` est `true` dans DynamoDB
- [ ] **Test API Gateway** : envoyer une requête GET vers `<Invoke URL>/students` et vérifier la réponse

### Informations à partager avec l'équipe

- [ ] URL de l'API Gateway communiquée à **Membre B**
- [ ] User Pool ID et Client ID Cognito communiqués à **Membre B**
- [ ] Nom du bucket S3 communiqué à **Membre B**
- [ ] Collection Rekognition opérationnelle validée par un test end-to-end

---

## 11. Conventions de nommage des ressources

| Ressource | Nom |
|---|---|
| Bucket S3 | `presences-faciales-photos-2026` |
| Collection Rekognition | `etudiants-collection` |
| Table DynamoDB (étudiants) | `students` |
| Table DynamoDB (présences) | `presences` |
| Rôle IAM | `LabRole` (AWS Academy) ou `lambda-presences-faciales-role` (compte standard) |
| Politique IAM | `lambda-presences-faciales-policy` (compte standard uniquement) |
| Lambda 1 | `IndexFaces` |
| Lambda 2 | `SearchFacesByImage` |
| Lambda 3 | `ManageStudents` |
| Lambda 4 | `GetPresences` |
| Lambda 5 | `CorrectPresence` |
| User Pool Cognito | `presences-faciales-userpool` |
| App Client Cognito | `presences-faciales-app` |
| API Gateway | `presences-faciales-api` |
| Stage API Gateway | `prod` |

---

## 12. Références utiles

- [Documentation Amazon Rekognition](https://docs.aws.amazon.com/rekognition/latest/dg/what-is.html)
- [Documentation AWS Lambda (Python)](https://docs.aws.amazon.com/lambda/latest/dg/lambda-python.html)
- [Documentation Amazon DynamoDB](https://docs.aws.amazon.com/dynamodb/latest/developerguide/Introduction.html)
- [Documentation Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html)
- [Documentation Amazon S3](https://docs.aws.amazon.com/s3/latest/userguide/Welcome.html)
- [Documentation API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html)
- [Boto3 Rekognition](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/rekognition.html)
- [AWS CLI — Référence des commandes](https://awscli.amazonaws.com/v2/documentation/api/latest/index.html)

---

> 💬 **En cas de blocage**, signalez-le immédiatement dans le canal de communication du groupe (WhatsApp/Discord). Tout blocage de plus d'1 heure doit être remonté pour être résolu collectivement (voir règles de collaboration dans `REPARTITION_TACHES.md`).

---

## 13. Gérer l'expiration des sessions Learner Lab

### 13.1 Comprendre ce qui expire et ce qui persiste

Lorsqu'une session Learner Lab expire (généralement après 4 heures d'inactivité ou en fin de lab), **il ne faut pas paniquer** : toutes les ressources AWS que vous avez créées sont préservées.

| Élément | Comportement à l'expiration |
|---|---|
| **Bucket S3** (fichiers inclus) | ✅ **Persiste** — aucune action requise |
| **Collection Rekognition** (visages indexés) | ✅ **Persiste** — aucune action requise |
| **Tables DynamoDB** (données incluses) | ✅ **Persiste** — aucune action requise |
| **Fonctions Lambda** (code inclus) | ✅ **Persistent** — aucune action requise |
| **Rôle IAM et politiques** | ✅ **Persistent** — aucune action requise |
| **User Pool Cognito** | ✅ **Persiste** — aucune action requise |
| **API Gateway** (routes et déploiement) | ✅ **Persiste** — aucune action requise |
| **`AWS_ACCESS_KEY_ID`** | ❌ **Change** — à récupérer au prochain démarrage |
| **`AWS_SECRET_ACCESS_KEY`** | ❌ **Change** — à récupérer au prochain démarrage |
| **`AWS_SESSION_TOKEN`** | ❌ **Change** — à récupérer au prochain démarrage |
| **Console AWS ouverte dans le navigateur** | ❌ **Expire** — à rouvrir depuis le Learner Lab |

> En résumé : **seuls les identifiants temporaires expirent**. Toute l'infrastructure (S3, DynamoDB, Rekognition, Lambda…) reste intacte.

---

### 13.2 Procédure de reprise après expiration de session

Suivez ces étapes à chaque fois que vous reprenez une session Learner Lab :

#### Étape 1 — Redémarrer le Learner Lab

1. Connectez-vous sur [awsacademy.instructure.com](https://awsacademy.instructure.com).
2. Accédez à votre cours **AWS Academy Machine Learning Foundations**.
3. Ouvrez le **Learner Lab** et cliquez sur **Start Lab**.
4. Attendez que le bouton devienne **vert** (1–2 min).
5. Cliquez sur **AWS** pour rouvrir la console AWS dans un nouvel onglet.

#### Étape 2 — Récupérer les nouveaux identifiants temporaires

1. Dans le Learner Lab, cliquez sur **AWS Details**.
2. Notez ou copiez les trois nouvelles valeurs :
   - `AWS_ACCESS_KEY_ID`
   - `AWS_SECRET_ACCESS_KEY`
   - `AWS_SESSION_TOKEN`

#### Étape 3 — Mettre à jour les identifiants sur votre machine locale (CLI)

Si vous utilisez **AWS CLI** sur votre machine locale, mettez à jour le profil avec les nouvelles valeurs :

```bash
aws configure set aws_access_key_id <NOUVEAU_AWS_ACCESS_KEY_ID>
aws configure set aws_secret_access_key <NOUVEAU_AWS_SECRET_ACCESS_KEY>
aws configure set aws_session_token <NOUVEAU_AWS_SESSION_TOKEN>
aws configure set region us-east-1
```

Vérifiez que les identifiants sont valides :

```bash
aws sts get-caller-identity
```

**Réponse attendue :**
```json
{
    "UserId": "AROAXXXXXXXXXXXXXXXXX:user...",
    "Account": "XXXXXXXXXXXX",
    "Arn": "arn:aws:sts::XXXXXXXXXXXX:assumed-role/..."
}
```

Si cette commande retourne une erreur, les identifiants n'ont pas été mis à jour correctement — recommencez l'étape 2.

#### Étape 4 — Vérifier que les ressources sont toujours présentes

Après une reprise de session, confirmez rapidement que vos ressources sont intactes avec les commandes CLI suivantes :

```bash
# Vérifier le bucket S3
aws s3 ls s3://presences-faciales-photos-2026

# Vérifier la collection Rekognition
aws rekognition list-collections --region us-east-1

# Vérifier les tables DynamoDB
aws dynamodb list-tables --region us-east-1

# Vérifier les fonctions Lambda
aws lambda list-functions --region us-east-1 --query 'Functions[].FunctionName'
```

Si toutes ces commandes retournent les ressources attendues, vous pouvez reprendre votre travail normalement.

#### Étape 5 — Mettre à jour les variables d'environnement Lambda (si nécessaire)

En règle générale, les fonctions Lambda n'utilisent **pas** les identifiants temporaires de votre session — elles utilisent le **rôle IAM** (`LabRole` en AWS Academy, ou `lambda-presences-faciales-role` sur un compte standard) qui leur est attaché, et ce rôle persiste entre les sessions. Aucune mise à jour n'est normalement requise pour les Lambdas.

> ⚠️ **Exception :** si vous avez codé en dur des identifiants temporaires dans les variables d'environnement Lambda (ce qui est à éviter), vous devrez les mettre à jour manuellement dans la console Lambda → onglet **Configuration** → **Environment variables**.

---

### 13.3 Bonnes pratiques pour limiter les interruptions

Adoptez ces habitudes pour travailler efficacement malgré l'expiration des sessions :

1. **Ne codez jamais les identifiants temporaires en dur** dans votre code Lambda ou front-end. Utilisez systématiquement :
   - Le rôle IAM attaché à Lambda (côté backend).
   - La configuration AWS CLI mise à jour (côté local).

2. **Sauvegardez votre code sur GitHub à chaque fin de séance** (au moins un `git push` par session de travail). Les ressources AWS persistent, mais votre code local ne sera préservé que si vous le versionnez. Voir la [section 13.6](#136-comment-sauvegarder-régulièrement-votre-travail) pour les étapes précises par type de travail.

3. **Notez les noms de vos ressources** une seule fois (dans le fichier `REPARTITION_TACHES.md` ou dans un fichier `.env.example`) pour ne pas devoir les rechercher à chaque reprise :
   - Nom du bucket S3
   - ID de la collection Rekognition
   - Noms des tables DynamoDB
   - User Pool ID et Client ID Cognito
   - URL de l'API Gateway

4. **Planifiez vos sessions de travail** sur des créneaux suffisamment longs pour accomplir une étape complète. Une session Learner Lab dure généralement jusqu'à 4 heures — cela correspond à une journée de développement dans notre planning.

5. **Évitez de laisser la session expirer en plein milieu d'une opération critique** (indexation de nombreux visages, déploiement d'une Lambda). Vérifiez le temps restant dans l'interface du Learner Lab avant de démarrer une longue opération.

---

### 13.4 Résolution des problèmes courants après reprise

| Symptôme | Cause probable | Solution |
|---|---|---|
| `ExpiredTokenException` dans les logs | Identifiants CLI non mis à jour | Exécutez l'étape 3 ci-dessus (mettre à jour les identifiants) |
| `InvalidClientTokenId` | Mauvaise clé d'accès copiée | Rouvrez **AWS Details** et recopiez les identifiants |
| La console AWS affiche une erreur d'accès | Session console expirée | Fermez l'onglet, retournez dans le Learner Lab et cliquez à nouveau sur **AWS** |
| Les ressources semblent manquantes dans la console | Mauvaise région sélectionnée | Vérifiez que `us-east-1` est bien sélectionné en haut à droite de la console AWS |
| `NoCredentialsError` dans le code Python local | Variables d'environnement non définies | Exportez les variables dans le terminal : `export AWS_ACCESS_KEY_ID=...` |

---

### 13.5 Exporter rapidement les identifiants (Linux / macOS)

Pour gagner du temps, copiez le bloc ci-dessous dans votre terminal en remplaçant les valeurs par celles affichées dans **AWS Details** :

```bash
export AWS_ACCESS_KEY_ID="<votre_access_key_id>"
export AWS_SECRET_ACCESS_KEY="<votre_secret_access_key>"
export AWS_SESSION_TOKEN="<votre_session_token>"
export AWS_DEFAULT_REGION="us-east-1"
```

Ces variables d'environnement seront utilisées automatiquement par AWS CLI et boto3 pour la durée de la session terminal.

> ⚠️ Ces variables sont temporaires : elles disparaissent à la fermeture du terminal. Si vous ouvrez un nouveau terminal, répétez cette étape.

---

### 13.6 Comment sauvegarder régulièrement votre travail

Il y a trois types de travail à sauvegarder pendant une session, chacun avec sa propre méthode.

---

#### A. Sauvegarder le code local (front-end et scripts Lambda) — via Git

Effectuez cette sauvegarde **au moins une fois en cours de séance** (après chaque fonctionnalité terminée) et **obligatoirement avant de fermer votre session** :

```bash
# 1. Vérifier les fichiers modifiés
git status

# 2. Ajouter tous les fichiers modifiés à l'index
git add .

# 3. Créer un commit avec un message descriptif
git commit -m "feat: description de ce qui a été fait"

# 4. Pousser vers GitHub
git push origin main
```

**Exemples de messages de commit utiles :**
```bash
git commit -m "feat: ajout page upload photo front-end"
git commit -m "feat: lambda IndexFaces - indexation S3 et DynamoDB"
git commit -m "fix: correction CORS API Gateway"
git commit -m "wip: intégration Cognito en cours"
```

> 💡 Si vous travaillez sur une fonctionnalité longue, utilisez le préfixe `wip:` (Work In Progress) pour signaler que ce commit est intermédiaire. Vous pouvez faire plusieurs commits dans la même session — il n'y a pas de limite.

---

#### B. Sauvegarder le code Lambda édité dans la console AWS

Lorsque vous modifiez une fonction Lambda **directement dans l'éditeur de la console AWS**, le code n'est pas automatiquement sur GitHub. Suivez ces étapes :

**Étape 1 — Déployer la fonction dans AWS (obligatoire pour qu'elle soit active)**

Dans l'éditeur Lambda de la console AWS, cliquez sur le bouton **Deploy** après chaque modification. Sans ce clic, vos changements ne sont pas sauvegardés dans AWS.

**Étape 2 — Copier le code dans un fichier local et committer sur GitHub**

1. Sélectionnez tout le code dans l'éditeur Lambda (`Ctrl+A` puis `Ctrl+C`).
2. Collez-le dans le fichier correspondant dans votre dépôt local (ex: `lambda/index_faces.py`).
3. Effectuez un commit Git (voir section A ci-dessus).

**Étape 3 — Alternative : télécharger le fichier `.zip` depuis la console**

1. Dans la console Lambda, onglet **Code** → bouton **Upload from** → **.zip file**.
2. Cliquez sur **Export function** (en haut à droite de l'éditeur) → **Download deployment package**.
3. Décompressez le `.zip` et copiez les fichiers Python dans votre dépôt local, puis commitez.

> ⚠️ **Ne comptez pas sur la console AWS** pour stocker votre code entre les sessions. Toujours avoir une copie sur GitHub est la seule garantie.

---

#### C. Sauvegarder les identifiants et références des ressources AWS

Les noms et identifiants de vos ressources AWS (URL d'API, IDs Cognito, nom du bucket…) doivent être notés une seule fois dans un fichier versionné. Créez un fichier `RESSOURCES_AWS.md` à la racine du dépôt :

```markdown
# Références des ressources AWS

| Ressource            | Valeur                                                         |
|----------------------|----------------------------------------------------------------|
| Bucket S3            | presences-faciales-photos-2026                                 |
| Collection Rekognition | etudiants-collection                                         |
| Table DynamoDB 1     | students                                                       |
| Table DynamoDB 2     | presences                                                      |
| Rôle IAM             | LabRole (AWS Academy) ou lambda-presences-faciales-role (compte standard) |
| User Pool ID Cognito | us-east-1_XXXXXXXXX  ← à compléter                            |
| Client ID Cognito    | XXXXXXXXXXXXXXXXXXXXXXXXXX  ← à compléter                     |
| URL API Gateway      | https://XXXXXXXXXX.execute-api.us-east-1.amazonaws.com/prod   |
| Région AWS           | us-east-1                                                      |
```

Committez ce fichier sur GitHub dès que vous avez créé ou mis à jour une ressource AWS. Ainsi, toute l'équipe a accès aux bonnes valeurs sans avoir à se reconnecter à la console.

> 💡 **Ne mettez jamais** les valeurs `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` ou `AWS_SESSION_TOKEN` dans ce fichier — ce sont des identifiants secrets qui changent à chaque session et ne doivent pas être versionnés.

---

#### D. Récapitulatif — que faire avant de fermer une session ?

Avant de fermer le Learner Lab ou d'arrêter votre travail, vérifiez cette mini-checklist :

- [ ] Le bouton **Deploy** a été cliqué pour chaque fonction Lambda modifiée dans la console AWS.
- [ ] Tout le code local (front-end, scripts Lambda) a été commité (`git add . && git commit -m "..."`) et poussé (`git push`).
- [ ] Les nouvelles URLs ou IDs de ressources AWS ont été ajoutés dans `RESSOURCES_AWS.md` et commités.
- [ ] Le dépôt GitHub est à jour : vérifiez sur `https://github.com/Mmf45/GestionPresencesElevesParReconnaissanceFaciale` que votre dernier commit apparaît bien.
