# Cahier des Charges
## Système de Gestion des Présences Élèves par Reconnaissance Faciale

**Cours :** AWS Academy Machine Learning Foundations  
**Date de remise :** Samedi 14 mars 2026  
**Présentation :** Lundi 16 mars 2026 (15 min/groupe)  
**Organisation :** Par groupe de 3

---

## 1. Présentation du Projet

### 1.1 Contexte

Dans un environnement scolaire, la gestion des présences est une tâche administrative répétitive et chronophage. Elle repose aujourd'hui sur une saisie manuelle effectuée par l'enseignant en début ou en fin de séance, ce qui est source d'erreurs et de pertes de temps.

### 1.2 Description générale

Ce projet a pour objectif de concevoir et réaliser un **Système de Gestion des Présences Élèves par Reconnaissance Faciale** s'appuyant sur le service cloud **Amazon Rekognition**. Le système permet de détecter automatiquement les visages présents dans une salle de classe — à partir d'une photo ou d'une vidéo — de les comparer à une collection de visages enregistrés, puis de générer automatiquement la fiche de présence correspondante.

### 1.3 Objectifs

- Automatiser l'enregistrement des présences en salle de classe.
- Réduire les erreurs et le temps consacré à l'appel.
- Offrir une interface simple et accessible aux enseignants.
- Garantir la traçabilité et la sécurité des données de présence.

---

## 2. Périmètre Fonctionnel

### 2.1 Acteurs du système

| Acteur | Rôle |
|---|---|
| **Administrateur** | Gère les comptes utilisateurs, les classes et la collection de visages |
| **Enseignant** | Déclenche la prise de présence, consulte et exporte les listes de présence |
| **Système (Amazon Rekognition)** | Détecte et compare les visages, renvoie les correspondances |

### 2.2 Besoins fonctionnels

#### BF-01 — Gestion des étudiants
- Enregistrer un nouvel étudiant (nom, prénom, classe, photo).
- Indexer la photo de l'étudiant dans une **collection Amazon Rekognition**.
- Modifier ou supprimer un étudiant.
- Consulter la liste des étudiants par classe.

#### BF-02 — Gestion des classes
- Créer, modifier et supprimer une classe.
- Associer des étudiants à une classe.

#### BF-03 — Prise de présence automatique
- Importer une photo ou une vidéo de la classe.
- Envoyer le média au service Amazon Rekognition pour détection et comparaison des visages.
- Récupérer les identités reconnues et les marquer comme « présents ».
- Marquer automatiquement comme « absents » les étudiants non détectés.

#### BF-04 — Gestion des fiches de présence
- Afficher la fiche de présence en temps réel après traitement.
- Permettre une correction manuelle par l'enseignant.
- Sauvegarder la fiche de présence (date, classe, liste présents/absents).

#### BF-05 — Rapports et exports
- Consulter l'historique des présences par étudiant, par classe ou par période.
- Exporter les fiches de présence au format PDF ou CSV.

### 2.3 Besoins non fonctionnels

| ID | Exigence | Détail |
|---|---|---|
| BNF-01 | **Performance** | La reconnaissance faciale doit s'effectuer en moins de 5 secondes pour une photo standard |
| BNF-02 | **Disponibilité** | L'application doit être accessible 24h/24, 7j/7 |
| BNF-03 | **Sécurité** | Les données personnelles (photos, noms) doivent être chiffrées au repos et en transit |
| BNF-04 | **Conformité** | Respect du RGPD : consentement explicite des étudiants requis pour l'utilisation de leurs données biométriques |
| BNF-05 | **Ergonomie** | Interface utilisateur simple, responsive et accessible sur ordinateur et tablette |
| BNF-06 | **Scalabilité** | Le système doit pouvoir gérer plusieurs classes et plusieurs centaines d'étudiants |
| BNF-07 | **Fiabilité** | Taux de reconnaissance cible ≥ 95 % dans des conditions d'éclairage normales |

---

## 3. Architecture de la Solution

### 3.1 Vue d'ensemble

```
┌──────────────┐     Photo / Vidéo      ┌─────────────────────────┐
│  Application │ ──────────────────────▶ │   Amazon S3             │
│  Front-End   │                         │  (stockage média)       │
│  (Web App)   │ ◀────────────────────── └──────────┬──────────────┘
└──────────────┘    Résultats présence              │ Trigger
                                                    ▼
                                         ┌──────────────────────────┐
                                         │  AWS Lambda              │
                                         │  (orchestration)         │
                                         └──────────┬───────────────┘
                                                    │
                              ┌─────────────────────┼────────────────────┐
                              ▼                     ▼                    ▼
                   ┌──────────────────┐  ┌──────────────────┐  ┌────────────────┐
                   │Amazon Rekognition│  │  Amazon DynamoDB  │  │  Amazon SNS    │
                   │(détection &      │  │  (présences,      │  │  (notifications│
                   │ comparaison)     │  │   étudiants)      │  │   optionnel)   │
                   └──────────────────┘  └──────────────────┘  └────────────────┘
```

### 3.2 Composants techniques

| Composant | Technologie | Rôle |
|---|---|---|
| Front-End | HTML / CSS / JavaScript (ou React) | Interface enseignant/administrateur |
| Stockage médias | Amazon S3 | Stockage des photos et vidéos importées |
| Reconnaissance faciale | Amazon Rekognition | Détection, indexation et comparaison de visages |
| Base de données | Amazon DynamoDB | Stockage des étudiants et des fiches de présence |
| Back-End / Logique métier | AWS Lambda (Python) | Orchestration des appels AWS |
| Authentification | Amazon Cognito | Gestion des comptes enseignants et administrateurs |

---

## 4. Flux de Fonctionnement Principal

```
1. L'enseignant se connecte à l'application web.
2. Il sélectionne sa classe et importe une photo (ou démarre un flux vidéo).
3. Le fichier est téléversé dans un bucket Amazon S3.
4. Un déclencheur Lambda est activé.
5. Lambda appelle Amazon Rekognition :
   a. DetectFaces : détection des visages dans l'image.
   b. SearchFacesByImage : comparaison avec la collection d'étudiants.
6. Les identités reconnues sont récupérées.
7. La fiche de présence est générée et stockée dans DynamoDB.
8. L'enseignant visualise, corrige si besoin, et valide la fiche.
9. La fiche peut être exportée en PDF/CSV.
```

---

## 5. Contraintes et Hypothèses

### 5.1 Contraintes techniques
- Utilisation obligatoire du service **Amazon Rekognition**.
- Déploiement sur **AWS Cloud**.
- La collection Rekognition doit être créée et alimentée avant la première utilisation.
- La qualité minimale des photos requise : résolution ≥ 640×480 px, visages bien éclairés et de face.

### 5.2 Contraintes légales et éthiques
- Obtention du consentement écrit de chaque étudiant (ou de son représentant légal s'il est mineur) avant l'enregistrement de ses données biométriques.
- Les données biométriques ne doivent pas être utilisées à d'autres fins que la gestion des présences.
- Droit à l'effacement : tout étudiant peut demander la suppression de ses données.

### 5.3 Hypothèses
- Les étudiants disposent d'une photo d'identité de bonne qualité au moment de leur inscription.
- L'enseignant dispose d'un appareil (ordinateur ou tablette) connecté à Internet en salle de classe.

---

## 6. Livrables du Projet

| # | Livrable | Description |
|---|---|---|
| 1 | **Document Projet** | Cahier des charges, analyse UML (2–3 diagrammes), architecture, captures d'écran |
| 2 | **Présentation PowerPoint** | Diaporama de présentation du projet (15 min) |
| 3 | **Code Source Front-End** | Archive `.zip` du code source de l'application web |

---

## 7. Planning

| Étape | Description | Échéance |
|---|---|---|
| 1 | Rédaction du cahier des charges | Semaine 1 |
| 2 | Modélisation UML et architecture | Semaine 1–2 |
| 3 | Configuration AWS (S3, Rekognition, DynamoDB, Lambda, Cognito) | Semaine 2 |
| 4 | Développement Front-End | Semaine 2–3 |
| 5 | Intégration et tests | Semaine 3 |
| 6 | Rédaction du document projet et du PowerPoint | Semaine 3–4 |
| 7 | **Remise du projet** | **14 mars 2026** |
| 8 | **Présentation (PowerPoint + Démo)** | **16 mars 2026** |

---

## 8. Glossaire

| Terme | Définition |
|---|---|
| **Amazon Rekognition** | Service AWS d'analyse d'images et de vidéos basé sur l'apprentissage automatique |
| **Collection Rekognition** | Conteneur côté AWS stockant les vecteurs de caractéristiques (feature vectors) des visages indexés |
| **Face Indexing** | Processus d'extraction et de stockage du vecteur de caractéristiques d'un visage dans une collection |
| **Fiche de présence** | Document listant les étudiants présents et absents pour une séance donnée |
| **RGPD** | Règlement Général sur la Protection des Données (règlement européen sur la vie privée) |
| **Lambda** | Service AWS d'exécution de code sans serveur (serverless) |
| **DynamoDB** | Base de données NoSQL entièrement gérée par AWS |
