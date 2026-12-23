# Modélisation

## 1. Cas d'utilisation

Mermaid n'a pas de diagramme UML de cas d'utilisation : il est représenté ici par un graphe acteurs → cas.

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

## 2. Processus métier (style BPMN, un couloir par rôle)

```mermaid
flowchart TB
    subgraph COM["Commercial"]
        c1[Créer la demande<br/>statut Brouillon] --> c2[Enregistrer]
        c2 --> c3{Prête ?}
        c3 -- non --> c1
        c3 -- oui --> c4[Soumettre<br/>statut Soumise]
    end
    subgraph SYS["Système (Power Automate)"]
        s1[E-mail : demande à valider]
        s2[E-mail : décision]
        s3[[Chaque jour 08:00 :<br/>devis envoyés depuis plus de 7 jours<br/>sans relance ouverte]]
        s4[Créer relance Niveau 1 / E-mail / À faire<br/>+ e-mail]
    end
    subgraph RES["Responsable"]
        r1[Examiner la demande] --> r2{Décision}
        r2 -- approuver --> r3[Statut Approuvée<br/>+ date de décision]
        r2 -- rejeter --> r4{Commentaire<br/>saisi ?}
        r4 -- non --> r1
        r4 -- oui --> r5[Statut Rejetée<br/>+ commentaire + date]
    end
    subgraph ADM["Admin ventes"]
        a1[Traiter la relance] --> a2[Marquer Envoyée]
        a2 --> a3[Clôturer]
    end

    c4 --> s1 --> r1
    r3 --> s2
    r5 --> s2
    s3 --> s4 --> a1
```

## 3. Modèle de données

```mermaid
erDiagram
    ACCOUNT ||--o{ QUOTE : "client (customerid)"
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
        datetime ib_datedenvoi "Date d'envoi (ajoutée)"
        lookup customerid
        state statecode
    }
    DEMANDE_DE_REMISE {
        guid ib_demandederemiseid
        string ib_numero "Numéro (primaire)"
        lookup ib_devis
        decimal ib_pourcentage
        memo ib_motif
        choice ib_statutdemande "Brouillon / Soumise / Approuvée / Rejetée / Appliquée"
        memo ib_commentaireresponsable
        datetime ib_datededecision
    }
    RELANCE_CLIENT {
        guid ib_relanceclientid
        string ib_nouvellecolonne "Numéro (primaire)"
        lookup ib_devis
        lookup ib_compte
        datetime ib_datederelance
        choice ib_niveau "Niveau 1 / 2 / 3"
        choice ib_canal "Téléphone / E-mail"
        choice ib_statutrelance "À faire / Envoyée / Clôturée"
    }
    OBJECTIF_COMMERCIAL {
        guid ib_canalid
        string ib_nouvellecolonne "Nom (primaire)"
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
        choice ib_role "Commercial / Responsable / Admin ventes"
    }
    SYSTEMUSER {
        guid systemuserid
        string fullname
    }
```

Remarques :
- La table Objectif commercial a pour nom logique `ib_canal` (nom donné lors de sa création, conservé car un nom logique ne peut pas être changé).
- Dans Relance client et Objectif commercial, la colonne primaire a pour nom logique `ib_nouvellecolonne` (affichée « Numéro » et « Nom »). Elle est obligatoire, c'est pourquoi le flux FX03 la remplit avec « Relance automatique » et l'application avec « Relance manuelle ».
- Utilisateur applicatif n'a pas de lien technique avec la table système des utilisateurs : le rapprochement se fait par l'e-mail (`User().Email`).

## 4. Exporter les diagrammes en image
1. Ouvrir https://mermaid.live
2. Coller le bloc de code (sans les lignes ```mermaid et ```).
3. Menu **Actions** > **PNG** ou **SVG**.
4. Insérer l'image dans le rapport.

Autre option : VS Code avec l'extension « Markdown Preview Mermaid Support », ou l'affichage direct sur GitHub (GitHub rend les blocs Mermaid).
