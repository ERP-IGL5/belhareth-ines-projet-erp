# Projet ERP – Gestion des ventes, validation des remises et relances clients

> **Dynamics 365 Sales a remplacé Dynamics NAV avec l'accord de l'enseignant.**

Projet individuel – IGL5 – Faculté des Sciences de Tunis.
Auteur : Belhareth Ines.

**Outils** : Microsoft Dataverse / Dynamics 365 Sales · Power Apps (application canvas) · Power Automate · Outlook (Office 365)

## Sommaire
1. [Présentation](#1-présentation)
2. [Architecture](#2-architecture)
3. [Composants](#3-composants)
4. [Modélisation et diagrammes](#4-modélisation-et-diagrammes)
5. [Installation et import](#5-installation-et-import)
6. [Comptes et rôles de démonstration](#6-comptes-et-rôles-de-démonstration)
7. [Captures d'écran](#7-captures-décran)
8. [Structure du dépôt](#8-structure-du-dépôt)
9. [Limites connues](#9-limites-connues)
10. [Ressources externes](#10-ressources-externes)

---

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

### Règles de gestion
| Id | Règle | Où elle est appliquée |
|---|---|---|
| RG1 | Une remise supérieure à 10 % doit être validée par le responsable | Circuit Soumettre → scrValidation, règle métier « Pourcentage valide » |
| RG2 | Un rejet exige un commentaire | Bouton Rejeter + règle métier « Commentaire obligatoire si rejet » |
| RG3 | Une demande soumise n'est plus modifiable | Bouton Enregistrer désactivé + règle métier « Verrouiller après soumission » |
| RG4 | Un devis envoyé depuis plus de 7 jours sans relance ouverte est relancé | Flux planifié FX03 - Relances auto |
| RG5 | La fin de période d'un objectif est après le début | Règle métier « Fin après début » |

---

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

**Principe d'intégration** : Power Apps n'appelle jamais les flux directement. L'application écrit dans Dataverse (`Patch`, `SubmitForm`) ; c'est la **modification d'une ligne** qui déclenche les flux d'approbation et de décision. Le flux FX03 est indépendant : il s'exécute chaque matin. Ce couplage faible permet de modifier l'application sans toucher aux flux.

---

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

Valeurs des choix (utilisées dans les flux) :

| Colonne | Valeurs |
|---|---|
| Statut demande | Brouillon 123290000 · Soumise 123290001 · Approuvée 123290002 · Rejetée 123290003 · Appliquée 123290004 |
| Statut relance | À faire 123290000 · Envoyée 123290001 · Clôturée 123290002 |
| Niveau | Niveau 1 123290000 · Niveau 2 123290001 · Niveau 3 123290002 |
| Canal | Téléphone 123290000 · E-mail 123290001 |
| Rôle (Utilisateur applicatif) | Commercial 123290000 · Responsable 123290001 · Admin ventes 123290002 |

### Règles métier (Dataverse)
- **Pourcentage valide** (Demande de remise)
- **Commentaire obligatoire si rejet** (Demande de remise)
- **Verrouiller après soumission** (Demande de remise)
- **Fin après début** (Objectif commercial)

### Rôles de sécurité
Commercial ventes, Responsable ventes, Admin ventes (détail des privilèges : `docs/documentation-technique.md`).

### Application canvas « Gestion des ventes » – écrans
| Écran | Rôle(s) | Contenu |
|---|---|---|
| scrAccueil | tous | Bienvenue, tuiles avec compteurs (Demandes, À approuver, Relances, Objectifs, Rapport) |
| scrListe | tous | Liste des demandes, filtre de statut, recherche, pastilles de statut |
| scrFormulaire | Commercial | Création / modification / soumission / suppression (avec confirmation) d'une demande |
| scrValidation | Responsable | Approuver / Rejeter (commentaire obligatoire pour un rejet) |
| scrRelances | Responsable, Admin ventes | Relances ouvertes, boutons Envoyée / Clôturer, + Nouvelle relance |
| scrFormRelance | Responsable, Admin ventes | Création / modification / suppression d'une relance |
| scrObjectifs | Responsable | Objectifs avec jauge Réalisé / Cible |
| scrFormObjectif | Responsable | Création / modification / suppression d'un objectif |
| scrRapport | Responsable | Remise moyenne, relances ouvertes, objectif du mois, demandes par statut |

### Flux Power Automate
| Flux | Déclencheur | Action |
|---|---|---|
| FL_Approval_Demande_Remise | Demande de remise modifiée (colonne Statut demande) | Si statut = Soumise : e-mail « demande à valider » |
| FL_Decision_Demande_Remise | Demande de remise modifiée (colonne Statut demande) | Si statut = Approuvée ou Rejetée : e-mail de décision |
| FX03 - Relances auto | Planifié, tous les jours à 08:00 | Crée une relance (Niveau 1, E-mail, À faire) pour chaque devis envoyé depuis plus de 7 jours sans relance ouverte |

---

## 4. Modélisation et diagrammes

Les diagrammes sont écrits en **Mermaid** : GitHub les affiche directement. Pour les insérer dans le rapport en image : copier le bloc dans https://mermaid.live puis **Actions > PNG / SVG**, et enregistrer l'image dans `docs/diagrammes/` (voir la [structure du dépôt](#8-structure-du-dépôt)).

### 4.1 Cas d'utilisation

```mermaid
flowchart LR
    C((Commercial))
    R((Responsable))
    A((Admin ventes))
    S((Système<br/>Power Automate))

    subgraph App["Application Gestion des ventes"]
        UC1([Créer / modifier une demande de remise])
        UC2([Soumettre une demande])
        UC3([Supprimer une demande en Brouillon])
        UC4([Approuver / rejeter une demande])
        UC5([Gérer les relances])
        UC6([Gérer les objectifs commerciaux])
        UC7([Consulter le rapport])
        UC8([Envoyer les notifications e-mail])
        UC9([Créer les relances automatiques])
    end

    C --- UC1
    C --- UC2
    C --- UC3
    R --- UC4
    R --- UC5
    R --- UC6
    R --- UC7
    A --- UC5
    S --- UC8
    S --- UC9
```

### 4.2 Processus métier (BPMN, un couloir par acteur)

Représentation BPMN simplifiée : chaque couloir (*lane*) correspond à un acteur, les losanges sont des passerelles exclusives (décisions), les cercles sont les événements de début et de fin.

```mermaid
flowchart LR
    subgraph COM["Couloir : Commercial"]
        start((Début)) --> c1["Créer la demande<br/>(statut Brouillon)"]
        c1 --> c2[Enregistrer]
        c2 --> c3{Demande prête ?}
        c3 -- non --> c1
        c3 -- oui --> c4["Soumettre<br/>(statut Soumise)"]
        c9["Lire l'e-mail<br/>de décision"] --> fin((Fin))
    end
    subgraph SYS["Couloir : Système (Power Automate)"]
        s1["FL_Approval :<br/>e-mail « à valider »"]
        s2["FL_Decision :<br/>e-mail de décision"]
    end
    subgraph RES["Couloir : Responsable"]
        r1[Examiner la demande] --> r2{Décision}
        r2 -- approuver --> r3["Statut Approuvée<br/>+ date de décision"]
        r2 -- rejeter --> r4{Commentaire<br/>saisi ?}
        r4 -- non --> r1
        r4 -- oui --> r5["Statut Rejetée<br/>+ commentaire + date"]
    end

    c4 --> s1 --> r1
    r3 --> s2
    r5 --> s2
    s2 --> c9
```

Processus planifié des relances (BPMN, événement de début temporisé) :

```mermaid
flowchart LR
    subgraph SYS2["Couloir : Système (FX03)"]
        t0(("08:00<br/>chaque jour")) --> f1["Lister les devis non gagnés / non fermés<br/>envoyés depuis plus de 7 jours"]
        f1 --> f2{Relance ouverte<br/>pour ce devis ?}
        f2 -- oui --> f5((Devis suivant))
        f2 -- non --> f3{Client = compte ?}
        f3 -- non --> f5
        f3 -- oui --> f4["Créer la relance<br/>Niveau 1 · E-mail · À faire<br/>+ e-mail"]
        f4 --> f5
    end
    subgraph ADM["Couloir : Admin ventes"]
        a1[Contacter le client] --> a2[Marquer « Envoyée »]
        a2 --> a3{Réponse du client ?}
        a3 -- oui --> a4[Clôturer] --> afin((Fin))
        a3 -- non --> a5["Nouvelle relance<br/>(niveau supérieur)"]
    end
    f4 --> a1
```

### 4.3 Diagrammes de séquence

**Soumission d'une demande** (Commercial → notification du responsable) :

```mermaid
sequenceDiagram
    actor C as Commercial
    participant PA as Power Apps
    participant DV as Dataverse
    participant F1 as FL_Approval_Demande_Remise
    participant O as Outlook
    actor R as Responsable

    C->>PA: Ouvre la demande (Brouillon) et clique Soumettre
    PA->>DV: Patch Statut demande = Soumise
    DV-->>PA: Ligne mise à jour
    PA-->>C: Notification « Demande soumise »
    DV-)F1: Déclencheur « ligne modifiée » (colonne Statut demande)
    F1->>F1: Condition Statut = 123290001 ?
    F1->>O: Envoyer un e-mail (V2) « à valider »
    O-)R: E-mail reçu
```

**Décision du responsable** (approbation ou rejet → notification du commercial) :

```mermaid
sequenceDiagram
    actor R as Responsable
    participant PA as Power Apps
    participant DV as Dataverse
    participant F2 as FL_Decision_Demande_Remise
    participant O as Outlook
    actor C as Commercial

    R->>PA: Sélectionne une demande Soumise
    alt Approuver
        R->>PA: Clique Approuver
        PA->>DV: Patch Approuvée + commentaire + date de décision
    else Rejeter
        R->>PA: Clique Rejeter
        alt Commentaire vide
            PA-->>R: Erreur « Un commentaire est obligatoire pour un rejet »
        else Commentaire saisi
            PA->>DV: Patch Rejetée + commentaire + date de décision
        end
    end
    DV-)F2: Déclencheur « ligne modifiée »
    F2->>F2: Condition Approuvée OU Rejetée ?
    F2->>DV: Obtenir l'utilisateur (Créé par)
    F2->>O: Envoyer un e-mail (V2) de décision
    O-)C: E-mail reçu
```

**Relances automatiques** (FX03) :

```mermaid
sequenceDiagram
    participant T as Récurrence 08:00
    participant F3 as FX03 - Relances auto
    participant DV as Dataverse
    participant O as Outlook
    actor A as Admin ventes

    T->>F3: Démarrage quotidien
    F3->>DV: Lister les Quotes envoyés depuis plus de 7 jours
    DV-->>F3: Liste des devis
    loop Pour chaque devis
        F3->>DV: Lister les relances non clôturées du devis
        DV-->>F3: Relances ouvertes
        opt Aucune relance ouverte et client = compte
            F3->>DV: Ajouter une ligne Relance client
            F3->>O: E-mail « Relance créée »
        end
    end
    A->>DV: Traite la relance depuis scrRelances
```

### 4.4 Cycle de vie d'une demande de remise (diagramme d'états)

```mermaid
stateDiagram-v2
    [*] --> Brouillon : Créer
    Brouillon --> Brouillon : Enregistrer
    Brouillon --> [*] : Supprimer (avec confirmation)
    Brouillon --> Soumise : Soumettre (e-mail au responsable)
    Soumise --> Approuvée : Approuver (e-mail de décision)
    Soumise --> Rejetée : Rejeter avec commentaire (e-mail de décision)
    Approuvée --> Appliquée : Remise appliquée au devis
    Rejetée --> [*]
    Appliquée --> [*]
```

### 4.5 Cycle de vie d'une relance (diagramme d'états)

```mermaid
stateDiagram-v2
    [*] --> AFaire : FX03 ou création manuelle
    AFaire : À faire
    AFaire --> Envoyee : Bouton Envoyée
    Envoyee : Envoyée
    AFaire --> Cloturee : Bouton Clôturer
    Envoyee --> Cloturee : Bouton Clôturer
    Cloturee : Clôturée
    Cloturee --> [*]
```

### 4.6 Modèle de données (entité-association)

```mermaid
erDiagram
    ACCOUNT ||--o{ QUOTE : "client"
    QUOTE ||--o{ DEMANDE_DE_REMISE : "Devis"
    QUOTE ||--o{ RELANCE_CLIENT : "Devis"
    ACCOUNT ||--o{ RELANCE_CLIENT : "Compte"
    SYSTEMUSER ||--o{ OBJECTIF_COMMERCIAL : "Commercial"

    ACCOUNT {
        guid accountid
        string name
    }
    QUOTE {
        guid quoteid
        string name
        datetime ib_datedenvoi
        lookup customerid
        state statecode
    }
    DEMANDE_DE_REMISE {
        guid ib_demandederemiseid
        string ib_numero
        lookup ib_devis
        decimal ib_pourcentage
        memo ib_motif
        choice ib_statutdemande
        memo ib_commentaireresponsable
        datetime ib_datededecision
    }
    RELANCE_CLIENT {
        guid ib_relanceclientid
        string ib_nouvellecolonne
        lookup ib_devis
        lookup ib_compte
        datetime ib_datederelance
        choice ib_niveau
        choice ib_canal
        choice ib_statutrelance
    }
    OBJECTIF_COMMERCIAL {
        guid ib_canalid
        string ib_nouvellecolonne
        lookup ib_commercial
        datetime ib_debutperiode
        datetime ib_finperiode
        money ib_montantcible
        money ib_montantrealise
    }
    UTILISATEUR_APPLICATIF {
        guid ib_utilisateurapplicatifid
        string ib_nom
        string ib_email
        choice ib_role
    }
    SYSTEMUSER {
        guid systemuserid
        string fullname
    }
```

`UTILISATEUR_APPLICATIF` n'a pas de lien technique avec les autres tables : l'application le retrouve par l'e-mail de connexion (`User().Email`).

### 4.7 Navigation entre les écrans

```mermaid
flowchart TD
    ACC[scrAccueil]
    ACC -->|Demandes| LST[scrListe]
    LST -->|+ Nouvelle demande / clic sur une ligne| FRM[scrFormulaire]
    FRM -->|Retour / après Enregistrer| LST
    ACC -->|"À approuver (Responsable)"| VAL[scrValidation]
    ACC -->|"Relances (Responsable, Admin ventes)"| REL[scrRelances]
    REL -->|+ Nouvelle relance / clic sur une ligne| FREL[scrFormRelance]
    FREL -->|Retour / après Enregistrer| REL
    ACC -->|"Objectifs (Responsable)"| OBJ[scrObjectifs]
    OBJ -->|+ Nouvel objectif / clic sur une ligne| FOBJ[scrFormObjectif]
    FOBJ -->|Retour / après Enregistrer| OBJ
    ACC -->|"Rapport (Responsable)"| RAP[scrRapport]
    VAL -->|Retour| ACC
    REL -->|Retour| ACC
    OBJ -->|Retour| ACC
    RAP -->|Retour| ACC
    LST -->|Retour| ACC
```

### 4.8 Contrôle d'accès par rôle

```mermaid
flowchart LR
    U([Utilisateur connecté]) --> L["App.OnStart :<br/>LookUp Utilisateurs applicatifs<br/>par User().Email"]
    L --> V{varRole}
    V -->|Commercial| VC["Tuiles : Demandes"]
    V -->|Responsable| VR["Tuiles : Demandes, À approuver,<br/>Relances, Objectifs, Rapport"]
    V -->|Admin ventes| VA["Tuiles : Demandes, Relances"]
    V -->|Aucun| VN["Aucune ligne trouvée :<br/>ajouter l'utilisateur dans la table"]
    VC -.accès direct à un écran réservé.-> G["Notify « Accès réservé »<br/>+ minuteur tmrGarde → scrAccueil"]
```

---

## 5. Installation et import

1. Disposer d'un environnement Power Platform **avec les applications Dynamics 365** (Dynamics 365 Sales), car la solution utilise les tables Quote et Account.
2. Power Apps > **Solutions** > **Importer une solution** > choisir le fichier `.zip` de la solution **VentesERP** (export non géré, voir `dynamics-sales/`).
3. Pendant l'import, **connecter les références de connexion** : Microsoft Dataverse et Office 365 Outlook.
4. Après l'import : activer les 3 flux (Solutions > VentesERP > Flux de cloud > Activer).
5. Charger les données de test (voir la section 6 de `docs/documentation-technique.md`) : utilisateurs applicatifs, devis avec Date d'envoi **et client**, demandes de remise.
6. Ajouter votre propre ligne dans **Utilisateurs applicatifs** (votre e-mail de connexion + un rôle), sinon `varRole` vaut « Aucun ».
7. Ouvrir l'application « Gestion des ventes » en mode Lecture.

> Les flux de démonstration envoient leurs e-mails à une seule adresse fixe. Modifier le champ « À » des actions « Envoyer un e-mail (V2) » avant toute autre utilisation.

---

## 6. Comptes et rôles de démonstration

Les données de test contiennent des utilisateurs applicatifs **fictifs**. Aucun mot de passe n'est publié dans ce dépôt ; ces adresses ne correspondent à aucun compte réel.

| Nom | E-mail (fictif) | Rôle prévu |
|---|---|---|
| Karim Commercial | karim.test@exemple.com | Commercial |
| Leila Responsable | leila.test@exemple.com | Responsable |
| Omar Admin | omar.test@exemple.com | Admin ventes |

Pour la démonstration, l'étudiante utilise son propre compte et change temporairement la colonne Rôle de sa ligne, puis exécute `App.OnStart`.

---

## 7. Captures d'écran


### 7.1 Dataverse / Dynamics 365 Sales
| Capture | Fichier |
|---|---|
| Solution VentesERP (liste des composants) | ![Solution VentesERP](docs/captures/01-solution-ventes-erp.png) |
| Table Demande de remise (colonnes) | ![Colonnes Demande de remise](docs/captures/02-table-demande-de-remise.png) |
| Règle métier « Commentaire obligatoire si rejet » | ![Règle métier](docs/captures/03-regle-commentaire-rejet.png) |
| Rôle de sécurité Responsable ventes | ![Rôle de sécurité](docs/captures/04-role-responsable-ventes.png) |

### 7.2 Application Power Apps
| Capture | Fichier |
|---|---|
| Accueil – rôle Responsable | ![Accueil](docs/captures/10-accueil-responsable.png) |
| Liste des demandes avec pastilles | ![Liste des demandes](docs/captures/11-liste-demandes.png) |
| Formulaire d'une demande | ![Formulaire](docs/captures/12-formulaire-demande.png) |
| Confirmation de suppression | ![Confirmation](docs/captures/13-confirmation-suppression.png) |
| Validation – rejet sans commentaire (erreur) | ![Rejet sans commentaire](docs/captures/14-validation-rejet-erreur.png) |
| Relances | ![Relances](docs/captures/15-relances.png) |
| Nouvelle relance | ![Nouvelle relance](docs/captures/16-nouvelle-relance.png) |
| Objectifs avec jauges | ![Objectifs](docs/captures/17-objectifs.png) |
| Rapport des ventes | ![Rapport](docs/captures/18-rapport.png) |

### 7.3 Power Automate
| Capture | Fichier |
|---|---|
| FL_Approval_Demande_Remise (conception) | ![FL_Approval](docs/captures/20-flux-approval.png) |
| FL_Decision_Demande_Remise (conception) | ![FL_Decision](docs/captures/21-flux-decision.png) |
| FX03 - Relances auto (conception) | ![FX03](docs/captures/22-flux-fx03.png) |
| Historique d'exécution des flux | ![Historique](docs/captures/23-historique-executions.png) |
| E-mail « demande à valider » | ![E-mail à valider](docs/captures/24-email-a-valider.png) |
| E-mail de décision | ![E-mail de décision](docs/captures/25-email-decision.png) |

### 7.4 API Web Dataverse
| Capture | Fichier |
|---|---|
| Réponse JSON de l'API Web (demandes de remise) | ![API Web](docs/captures/30-api-web-json.png) |




### Conventions
- **Noms de fichiers** : minuscules, mots séparés par des tirets, sans accents ni espaces (`10-accueil-responsable.png`).
- **Dossiers vides** : un fichier `.gitkeep` les garde dans Git en attendant leur contenu.
- **Commits** : un commit par étape, message en français à l'impératif (« Ajoute l'écran de rapport »), lié à son ticket (`#12`).
- **Kanban** : un ticket GitHub par tâche, colonnes À faire / En cours / Terminé ; les tickets sont fermés seulement quand le résultat est vérifié.
- **Sécurité** : aucune donnée réelle, aucun mot de passe ni secret dans le dépôt.

---



## 8. Ressources externes
 liste des pages Microsoft Learn, vidéos ou tutoriels réellement consultés, avec leur lien.