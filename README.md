# Projet ERP – Gestion des ventes, validation des remises et relances clients

> **Dynamics 365 Sales a remplacé Dynamics NAV avec l'accord de l'enseignant.**

Projet individuel – IGL5 – Faculté des Sciences de Tunis.
Auteur : Belhareth Ines.

## 1. Présentation

### Problème
Dans une équipe commerciale, les remises accordées sur les devis sont souvent négociées oralement, sans trace ni validation. Les devis envoyés aux clients ne sont pas relancés de façon systématique. Résultat : des remises non contrôlées et des ventes perdues faute de suivi.

### Objectifs
- Tracer chaque demande de remise (numéro, devis, pourcentage, motif, statut).
- Faire valider les remises par un responsable (approbation ou rejet avec commentaire obligatoire).
- Notifier automatiquement les personnes concernées par e-mail.
- Créer automatiquement des relances pour les devis envoyés depuis plus de 7 jours.
- Suivre les objectifs commerciaux et disposer d'un état métier (écran Rapport).

### Rôles
| Rôle | Ce qu'il fait dans l'application |
|---|---|
| Commercial | Crée, modifie (en Brouillon), soumet et supprime (en Brouillon) ses demandes de remise |
| Responsable | Approuve ou rejette les demandes soumises, gère les relances, les objectifs commerciaux et consulte le rapport |
| Admin ventes | Traite les relances clients (créer, modifier, marquer « Envoyée », clôturer, supprimer) |

Le rôle d'un utilisateur est lu dans la table **Utilisateurs applicatifs** (colonne Rôle) au démarrage de l'application (`App.OnStart`, variable `varRole`).

## 2. Architecture

```mermaid
flowchart LR
    subgraph D365["Dataverse / Dynamics 365 Sales (environnement Sales Trial)"]
        T1[(Demande de remise)]
        T2[(Relance client)]
        T3[(Objectif commercial)]
        T4[(Utilisateurs applicatifs)]
        T5[(Quotes / Devis)]
        T6[(Accounts / Comptes)]
        BR[Règles métier]
    end
    PA["Power Apps<br/>application canvas<br/>« Gestion des ventes »"]
    PF["Power Automate<br/>FL_Approval_Demande_Remise<br/>FL_Decision_Demande_Remise<br/>FX03 - Relances auto"]
    OUT["Outlook (Office 365)<br/>e-mails"]
    PA <-->|lecture / écriture| D365
    D365 -->|déclencheur : ligne modifiée| PF
    PF -->|planifié : création de relances| T2
    PF -->|Envoyer un e-mail V2| OUT
```

## 3. Composants

### Tables Dataverse (solution VentesERP, préfixe `ib_`)
| Table (nom affiché) | Nom logique | Rôle |
|---|---|---|
| Demande de remise | `ib_demandederemise` | Demande de remise sur un devis (Numéro, Devis, Pourcentage, Motif, Statut demande, Commentaire responsable, Date de décision) |
| Relance client | `ib_relanceclient` | Relance d'un devis (Numéro, Devis, Compte, Date de relance, Niveau, Canal, Statut relance) |
| Objectif commercial | `ib_canal` (nom logique hérité d'une première création) | Objectif d'un commercial sur une période (Nom, Commercial, Début période, Fin période, Montant cible, Montant réalisé) |
| Utilisateur applicatif | `ib_utilisateurapplicatif` | Nom, E-mail, Rôle (Commercial / Responsable / Admin ventes) |
| Quote (standard) | `quote` | Devis Dynamics 365 Sales, colonne ajoutée **Date d'envoi** (`ib_datedenvoi`) |
| Account (standard) | `account` | Clients |

### Règles métier (Dataverse)
- **Pourcentage valide** (Demande de remise)
- **Commentaire obligatoire si rejet** (Demande de remise)
- **Verrouiller après soumission** (Demande de remise)
- **Fin après début** (Objectif commercial)

### Rôles de sécurité
Commercial ventes, Responsable ventes, Admin ventes (détail des privilèges : `docs/documentation-technique.md`).

### Application canvas « Gestion des ventes » – écrans
scrAccueil, scrListe, scrFormulaire, scrValidation, scrRelances, scrFormRelance, scrObjectifs, scrFormObjectif, scrRapport.

### Flux Power Automate
| Flux | Déclencheur | Action |
|---|---|---|
| FL_Approval_Demande_Remise | Demande de remise modifiée (colonne Statut demande) | Si statut = Soumise : e-mail « demande à valider » |
| FL_Decision_Demande_Remise | Demande de remise modifiée (colonne Statut demande) | Si statut = Approuvée ou Rejetée : e-mail de décision |
| FX03 - Relances auto | Planifié, tous les jours à 08:00 | Crée une relance (Niveau 1, E-mail, À faire) pour chaque devis envoyé depuis plus de 7 jours sans relance ouverte |

## 4. Installation et import

1. Disposer d'un environnement Power Platform **avec les applications Dynamics 365** (Dynamics 365 Sales), car la solution utilise les tables Quote et Account.
2. Power Apps > **Solutions** > **Importer une solution** > choisir le fichier `.zip` de la solution **VentesERP** (export non géré, voir `dynamics-sales/`).
3. Pendant l'import, **connecter les références de connexion** : Microsoft Dataverse et Office 365 Outlook.
4. Après l'import : activer les 3 flux (Solutions > VentesERP > Flux de cloud > Activer).
5. Charger les données de test (voir la section 6 de `docs/documentation-technique.md`) : utilisateurs applicatifs, devis avec Date d'envoi et client, demandes de remise.
6. Ajouter votre propre ligne dans **Utilisateurs applicatifs** (votre e-mail de connexion + un rôle), sinon `varRole` vaut « Aucun ».
7. Ouvrir l'application « Gestion des ventes » en mode Lecture.

> Les flux de démonstration envoient leurs e-mails à une seule adresse fixe. Modifier le champ « À » des actions « Envoyer un e-mail (V2) » avant toute autre utilisation.

## 5. Comptes et rôles de démonstration

Les données de test contiennent des utilisateurs applicatifs **fictifs**. Aucun mot de passe n'est publié dans ce dépôt ; ces adresses ne correspondent à aucun compte réel.

| Nom | E-mail (fictif) | Rôle prévu |
|---|---|---|
| Karim Commercial | karim.test@exemple.com | Commercial |
| Leila Responsable | leila.test@exemple.com | Responsable (à vérifier : la ligne était à « Commercial » le 15/12/2026) |
| Omar Admin | omar.test@exemple.com | Admin ventes |

Pour la démonstration, l'étudiant utilise son propre compte et change temporairement la colonne Rôle de sa ligne, puis exécute `App.OnStart`.

