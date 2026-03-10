# Répartition des Tâches — Groupe de 3
## Objectif : terminer le projet au plus tard **vendredi 13 mars 2026** (J-1 avant la deadline officielle)

**Deadline officielle :** Samedi 14 mars 2026  
**Cible interne :** Vendredi 13 mars 2026 (journée tampon pour corrections de dernière minute)  
**Présentation :** Lundi 16 mars 2026

---

## Profils des membres

| Membre | Rôle principal | Compétences mobilisées |
|---|---|---|
| **Membre A** | Chef de projet / Architecte Cloud | AWS (S3, Rekognition, Lambda, DynamoDB, Cognito), Python |
| **Membre B** | Développeur Front-End | HTML, CSS, JavaScript (ou React), UX/UI |
| **Membre C** | Documentaliste / Intégrateur | Rédaction, UML, PowerPoint, tests fonctionnels |

> 💡 Les rôles peuvent être ajustés selon les compétences réelles de chacun. L'important est que chaque membre soit propriétaire de ses tâches et signale immédiatement tout blocage.

---

## Vue d'ensemble du planning (4 jours)

```
           Mar. 10     Mer. 11     Jeu. 12     Ven. 13      Sam. 14
           (J1)        (J2)        (J3)        (J4 — cible) (deadline)
Membre A  Setup AWS   Lambda +   Tests AWS   Corrections  🏁 Remise
                      DynamoDB   end-to-end  + intégra-
                      + Cognito               tion finale
Membre B  Maquette    Pages UI   Intégration  Corrections  🏁 Remise
          + setup     complètes  front↔back  + export zip
Membre C  UML x2      Diagramme  Captures    PowerPoint   🏁 Remise
                      archi +    d'écran +   finalisé +
                      rédaction  rédaction   relecture
```

---

## Détail jour par jour

### 🗓️ Mardi 10 mars — J1 : Lancement

> **Réunion de kick-off le matin (30 min)** : partage des accès AWS, définition des conventions de nommage, création du dépôt / branche de travail.

| Membre | Tâches | Durée estimée |
|---|---|---|
| **A** | Créer le compte / espace AWS Academy, créer le bucket S3, créer la collection Amazon Rekognition, poser le squelette de la fonction Lambda | ~3 h |
| **B** | Initialiser le projet front-end (structure de fichiers HTML/CSS/JS ou React), créer la maquette des 4 écrans principaux (login, dashboard, upload photo, fiche de présence) | ~3 h |
| **C** | Réaliser le diagramme de cas d'utilisation (UML) et le diagramme de séquence (flux de prise de présence) | ~3 h |

**Point de synchronisation en fin de journée (15 min)** : chacun présente son avancement et signale les blocages.

---

### 🗓️ Mercredi 11 mars — J2 : Développement cœur

| Membre | Tâches | Durée estimée |
|---|---|---|
| **A** | Développer la Lambda d'**indexation** (IndexFaces) et la Lambda de **recherche** (SearchFacesByImage), configurer DynamoDB (tables `students`, `presences`), configurer Cognito (User Pool pour l'authentification) | ~5 h |
| **B** | Développer les 4 pages UI complètes avec données mockées : page de connexion, tableau de bord classe, page d'upload photo, page de fiche de présence (liste présents/absents) | ~5 h |
| **C** | Réaliser le diagramme de composants/déploiement (architecture AWS), rédiger les sections 1 à 4 du document projet (présentation, besoins, architecture, flux) | ~5 h |

**Point de synchronisation en fin de journée (15 min)**.

---

### 🗓️ Jeudi 12 mars — J3 : Intégration & tests

| Membre | Tâches | Durée estimée |
|---|---|---|
| **A** | Tester le pipeline AWS de bout en bout (indexer 5–10 visages de test, déclencher une prise de présence via une photo), corriger les bugs Lambda, documenter les URLs / endpoints API | ~4 h |
| **B** | Brancher le front-end sur le backend AWS réel (remplacement des données mockées par les vrais appels Lambda/API Gateway ou SDK AWS), implémenter l'export CSV / PDF | ~4 h |
| **C** | Prendre les captures d'écran de toutes les fonctionnalités (indexation, prise de présence, fiche générée, export), rédiger les sections 5 à 8 du document projet (contraintes, livrables, captures, glossaire), commencer le PowerPoint | ~5 h |

**Point de synchronisation en fin de journée (30 min)** : démo interne rapide du système end-to-end.

---

### 🗓️ Vendredi 13 mars — J4 : Finalisation (🎯 cible de livraison)

| Créneau | Membre A | Membre B | Membre C |
|---|---|---|---|
| **Matin** | Corrections bugs remontés par la démo interne, vérifier les droits IAM, tester sur différentes photos | Corrections UI, vérifier la responsivité, préparer l'archive `.zip` du code source | Finaliser le PowerPoint (max 15 diapositives), dernière relecture du document projet |
| **Après-midi** | **Revue collective** (1 h) : relecture du document, répétition rapide de la démo, vérification de tous les livrables | **Revue collective** (1 h) | **Revue collective** (1 h) |
| **Soir** | ✅ Tout est prêt — remise possible dès vendredi soir | ✅ | ✅ |

---

## Checklist des livrables (à cocher avant remise)

### Document Projet
- [ ] Cahier des charges (`CAHIER_DES_CHARGES.md` ✅ déjà rédigé)
- [ ] Diagramme de cas d'utilisation (Membre C)
- [ ] Diagramme de séquence (Membre C)
- [ ] Diagramme de composants / déploiement (Membre C)
- [ ] Section architecture rédigée (Membre C)
- [ ] Captures d'écran de la solution (Membre C)
- [ ] Compilation en PDF du document complet (Membre C)

### Code Source
- [ ] Authentification (Cognito) fonctionnelle (Membre A)
- [ ] Indexation des visages (Rekognition + S3 + Lambda) (Membre A)
- [ ] Prise de présence automatique (Rekognition SearchFacesByImage) (Membre A)
- [ ] Interface complète 4 écrans (Membre B)
- [ ] Intégration front ↔ backend (Membre B)
- [ ] Export CSV / PDF (Membre B)
- [ ] Archive `.zip` du code source (Membre B)

### Présentation
- [ ] PowerPoint finalisé (max 15 slides, 15 min) (Membre C)
- [ ] Répétition démo en groupe (tous)

---

## Règles de collaboration

1. **Communication** : canal de messagerie commun (WhatsApp / Discord) actif en permanence pendant les 4 jours.
2. **Blocage** : toute personne bloquée plus de **1 heure** doit signaler au groupe pour débloquer collectivement.
3. **Versionnage** : tout le code est poussé sur le dépôt GitHub au moins **une fois par jour** (fin de journée).
4. **Réunions** : 15–30 min de synchronisation en fin de chaque journée (voir planning).
5. **Journée tampon** : le samedi 14 est réservé aux corrections ultra-urgentes uniquement — on ne compte pas dessus pour finir.

---

## Récapitulatif des responsabilités

| Livrable | Responsable principal | Validé par |
|---|---|---|
| Configuration AWS complète | Membre A | Membre B (test depuis le front) |
| Code front-end | Membre B | Membre A (test intégration) |
| Diagrammes UML (3) | Membre C | Membres A & B |
| Document projet (PDF) | Membre C | Tous |
| PowerPoint | Membre C | Tous |
| Archive `.zip` code | Membre B | Membre A |
| Démo finale | Membre A + B | Membre C (capture d'écran) |
