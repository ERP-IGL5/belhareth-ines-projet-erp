# Lire les demandes de remise par l'API Web Dataverse

L'API Web Dataverse est un service **OData v4**. C'est l'équivalent des Web Services OData de Dynamics NAV. Elle est créée automatiquement pour chaque table : il n'y a rien à publier.

## 1. Valeurs de mon environnement
| Élément | Valeur |
|---|---|
| URL de l'organisation | `https://org6891353e.crm4.dynamics.com` |
| Version de l'API | `v9.2` |
| Table | Demande de remise (nom logique `ib_demandederemise`) |
| Nom du jeu d'entités | `ib_demandederemises` |

Autres tables de la solution VentesERP :

| Table | Jeu d'entités |
|---|---|
| Relance client | `ib_relanceclients` |
| Objectif commercial | `ib_canals` (nom technique `ib_canal`) |
| Utilisateur applicatif | `ib_utilisateurapplicatifs` |

Les noms ont été relevés dans la réponse de l'API :
`/api/data/v9.2/EntityDefinitions?$select=LogicalName,EntitySetName&$filter=startswith(LogicalName,'ib_')`

## 2. Colonnes utiles de la table Demande de remise
| Colonne | Contenu |
|---|---|
| `ib_numero` | Numéro automatique (à partir de 1000) |
| `ib_pourcentage` | Pourcentage de remise |
| `ib_motif` | Motif de la demande |
| `ib_statutdemande` | Statut (choix, valeur numérique) |
| `ib_commentaireresponsable` | Commentaire du responsable |
| `ib_datededecision` | Date de décision |
| `_ib_devis_value` | Identifiant du devis lié |

Valeurs du choix `ib_statutdemande` :

| Valeur | Libellé |
|---|---|
| 123290000 | Brouillon |
| 123290001 | Soumise |
| 123290002 | Approuvée |
| 123290003 | Rejetée |
| 123290004 | Appliquée |

## 3. Requêtes de lecture
Dans un navigateur connecté au même compte que Power Apps (la session sert d'authentification) :

**Les 3 premières demandes**
```
https://org6891353e.crm4.dynamics.com/api/data/v9.2/ib_demandederemises?$top=3
```

**Colonnes choisies**
```
https://org6891353e.crm4.dynamics.com/api/data/v9.2/ib_demandederemises?$select=ib_numero,ib_motif,ib_pourcentage,ib_statutdemande&$top=3
```

**Demandes soumises** (statut 123290001)
```
https://org6891353e.crm4.dynamics.com/api/data/v9.2/ib_demandederemises?$select=ib_numero,ib_pourcentage,ib_motif&$filter=ib_statutdemande eq 123290001
```

**Tri par pourcentage décroissant**
```
https://org6891353e.crm4.dynamics.com/api/data/v9.2/ib_demandederemises?$select=ib_numero,ib_pourcentage&$orderby=ib_pourcentage desc
```

Pour afficher le libellé du statut à la place du nombre, il faut ajouter l'en-tête HTTP
`Prefer: odata.include-annotations="OData.Community.Display.V1.FormattedValue"`
avec un client comme Postman (le navigateur seul ne permet pas de l'ajouter).

## 4. Réponse obtenue
Extrait réel de la réponse à la première requête, limité aux colonnes principales :

```json
{
  "@odata.context": "https://org6891353e.crm4.dynamics.com/api/data/v9.2/$metadata#ib_demandederemises",
  "value": [
    { "ib_numero": "1001", "ib_motif": "Volume important",
      "ib_pourcentage": 12.0, "ib_statutdemande": 123290000,
      "ib_commentaireresponsable": null },
    { "ib_numero": "1002", "ib_motif": "Concurrence",
      "ib_pourcentage": 15.0, "ib_statutdemande": 123290001,
      "ib_commentaireresponsable": null },
    { "ib_numero": "1003", "ib_motif": "Fin de série",
      "ib_pourcentage": 20.0, "ib_statutdemande": 123290003,
      "ib_commentaireresponsable": "Remise trop élevée" }
  ]
}
```

Lecture : la demande 1001 est en Brouillon, la 1002 est Soumise, la 1003 est Rejetée avec son commentaire. Ces trois lignes correspondent à celles de l'application.

Capture : `captures/api-json.png`

## 5. Utilisation dans le projet
- **Power Apps** : le connecteur Dataverse envoie ces requêtes OData quand les formules `Filter`, `Sort` ou `Patch` s'exécutent.
- **Power Automate** : le flux FX03 écrit un filtre OData à la main dans l'action « Lister les lignes » (`statecode ne 2 and ib_datedenvoi lt ...`). Les flux d'approbation et de décision se déclenchent sur la modification d'une ligne de cette même table.

## 6. À expliquer à l'oral
- OData est un protocole REST standard : une URL, plus des paramètres `$select`, `$filter`, `$orderby`, `$top`.
- L'authentification utilise un jeton OAuth 2.0 (Microsoft Entra ID). Un outil sans jeton, comme Postman sans configuration, reçoit une erreur **401 Unauthorized**.
- L'API applique les mêmes rôles de sécurité que l'application.
- Les statuts sont stockés comme des nombres (123290000 à 123290004).