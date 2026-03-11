# Diagramme de Cas d'Utilisation

## Système de Gestion des Présences Élèves par Reconnaissance Faciale

---

## Diagramme

![Diagramme de cas d'utilisation](diagrams/diagramme_cas_utilisation.svg)

> 📄 **Source PlantUML :** [`diagrams/diagramme_cas_utilisation.puml`](diagrams/diagramme_cas_utilisation.puml)

---

## 1. Acteurs

| Acteur | Type | Description |
|--------|------|-------------|
| **Administrateur** | Primaire | Gère les comptes utilisateurs, les classes et la collection de visages Rekognition |
| **Enseignant** | Primaire | Déclenche la prise de présence, consulte et exporte les listes de présence |
| **Amazon Rekognition** | Secondaire / Système externe | Détecte et compare les visages, renvoie les correspondances |

---

## 2. Cas d'Utilisation

### 2.1 Authentification

| ID | Cas d'utilisation | Acteur(s) | Description |
|----|-------------------|-----------|-------------|
| UC-01 | **S'authentifier** | Administrateur, Enseignant | Connexion sécurisée via Amazon Cognito |

---

### 2.2 Gestion des Étudiants (BF-01)

| ID | Cas d'utilisation | Acteur(s) | Relation | Description |
|----|-------------------|-----------|----------|-------------|
| UC-02 | **Gérer les étudiants** | Administrateur | — | Point d'entrée principal pour la gestion des étudiants |
| UC-02a | Enregistrer un étudiant | Administrateur | `<<include>>` UC-02 | Saisir nom, prénom, classe et photo ; indexer le visage dans Amazon Rekognition |
| UC-02b | Modifier un étudiant | Administrateur | `<<include>>` UC-02 | Mettre à jour les informations ou la photo d'un étudiant |
| UC-02c | Supprimer un étudiant | Administrateur | `<<include>>` UC-02 | Supprimer l'étudiant et son visage de la collection Rekognition |
| UC-02d | Consulter la liste des étudiants | Administrateur | `<<extend>>` UC-02 | Afficher les étudiants par classe (consultation optionnelle, lecture seule) |

---

### 2.3 Gestion des Classes (BF-02)

| ID | Cas d'utilisation | Acteur(s) | Relation | Description |
|----|-------------------|-----------|----------|-------------|
| UC-03 | **Gérer les classes** | Administrateur | — | Point d'entrée principal pour la gestion des classes |
| UC-03a | Créer une classe | Administrateur | `<<include>>` UC-03 | Créer une nouvelle classe avec son libellé |
| UC-03b | Modifier une classe | Administrateur | `<<include>>` UC-03 | Mettre à jour les informations d'une classe |
| UC-03c | Supprimer une classe | Administrateur | `<<include>>` UC-03 | Supprimer une classe et ses associations |
| UC-03d | Gérer l'association étudiants–classe | Administrateur | `<<include>>` UC-03 | Rattacher ou retirer des étudiants d'une classe (gestion de l'appartenance) |

---

### 2.4 Prise de Présence Automatique (BF-03 & BF-04)

| ID | Cas d'utilisation | Acteur(s) | Relation | Description |
|----|-------------------|-----------|----------|-------------|
| UC-04 | **Prendre les présences** | Enseignant | — | Lancer le processus de prise de présence pour une séance |
| UC-04a | Importer une photo / vidéo | Enseignant | `<<include>>` UC-04 | Téléverser un fichier média vers Amazon S3 |
| UC-04b | Reconnaître les visages | Enseignant, Amazon Rekognition | `<<include>>` UC-04 | Appeler `DetectFaces` puis `SearchFacesByImage` ; générer la liste présents/absents |
| UC-04c | Corriger manuellement | Enseignant | `<<extend>>` UC-04b | Modifier ponctuellement le statut d'un étudiant en cas d'erreur de reconnaissance |
| UC-04d | Sauvegarder la fiche | Enseignant | `<<include>>` UC-04b | Enregistrer la fiche de présence dans Amazon DynamoDB |

---

### 2.5 Rapports et Exports (BF-05)

| ID | Cas d'utilisation | Acteur(s) | Relation | Description |
|----|-------------------|-----------|----------|-------------|
| UC-05 | **Consulter les présences** | Enseignant | — | Afficher l'historique des présences (par étudiant, classe ou période) |
| UC-06 | **Exporter les fiches de présence** | Enseignant | — | Générer un rapport exportable |
| UC-06a | Exporter en PDF | Enseignant | `<<extend>>` UC-06 | Générer et télécharger un fichier PDF de la fiche |
| UC-06b | Exporter en CSV | Enseignant | `<<extend>>` UC-06 | Générer et télécharger un fichier CSV de la fiche |

---

## 3. Relations entre Cas d'Utilisation

| Relation | Type | Signification |
|----------|------|---------------|
| `UC-02 ..> UC-02a/b/c` | `<<include>>` | Gérer les étudiants inclut obligatoirement l'enregistrement, la modification et la suppression |
| `UC-02 ..> UC-02d` | `<<extend>>` | Consulter la liste est optionnelle (lecture seule, pas systématiquement nécessaire) |
| `UC-03 ..> UC-03a/b/c/d` | `<<include>>` | Gérer les classes inclut obligatoirement les sous-cas |
| `UC-04 ..> UC-04a` | `<<include>>` | La prise de présence inclut toujours l'import de média |
| `UC-04 ..> UC-04b` | `<<include>>` | La prise de présence inclut toujours la reconnaissance faciale |
| `UC-04b ..> UC-04c` | `<<extend>>` | La correction manuelle est optionnelle (extension conditionnelle) |
| `UC-04b ..> UC-04d` | `<<include>>` | La sauvegarde de la fiche est systématique après reconnaissance |
| `UC-06 ..> UC-06a/b` | `<<extend>>` | L'export en PDF ou CSV est une option choisie par l'enseignant |

---

## 4. Flux Principal (Scénario Nominal)

```
1.  L'enseignant s'authentifie (UC-01).
2.  Il sélectionne sa classe et déclenche la prise de présence (UC-04).
3.  Il importe une photo ou une vidéo de la salle de classe (UC-04a).
4.  Le fichier est téléversé dans Amazon S3.
5.  La fonction AWS Lambda est déclenchée automatiquement.
6.  Lambda appelle Amazon Rekognition (UC-04b) :
    a. DetectFaces — détecte tous les visages dans l'image.
    b. SearchFacesByImage — compare chaque visage à la collection d'étudiants.
7.  Les étudiants reconnus sont marqués « présents », les autres « absents ».
8.  L'enseignant consulte la fiche générée.
9.  Si besoin, il corrige manuellement un statut (UC-04c).
10. La fiche est sauvegardée dans DynamoDB (UC-04d).
11. L'enseignant peut exporter la fiche en PDF ou CSV (UC-06a / UC-06b).
```

---

## 5. Contraintes et Préconditions

| Cas d'utilisation | Précondition |
|-------------------|--------------|
| S'authentifier | Compte Amazon Cognito valide |
| Enregistrer un étudiant | Consentement écrit de l'étudiant (RGPD) ; photo de bonne qualité (≥ 640×480 px) |
| Reconnaître les visages | Collection Rekognition créée et alimentée ; image bien éclairée |
| Exporter les fiches | Au moins une fiche de présence sauvegardée |
