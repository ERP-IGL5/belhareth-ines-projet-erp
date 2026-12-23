# Équivalences Dynamics NAV → Dynamics 365 Sales

Le sujet demandait Dynamics NAV. Le projet est réalisé avec Dynamics 365 Sales (plateforme Dataverse) ; voici comment chaque exigence NAV est couverte.

| Exigence NAV | Équivalent dans ce projet | Où le voir |
|---|---|---|
| 3 objets personnalisés (tables) | 3 tables Dataverse personnalisées : **Demande de remise**, **Relance client**, **Objectif commercial** (+ Utilisateur applicatif pour les rôles de l'application) | Solution VentesERP > Tables |
| Paramétrage | Données de base : comptes (Accounts), devis (Quotes) avec Date d'envoi, utilisateurs applicatifs et leur rôle, choix (statuts, niveaux, canaux) | Tables Account, Quote, Utilisateur applicatif |
| Codeunit (logique métier) | **Règles métier** Dataverse (Pourcentage valide, Commentaire obligatoire si rejet, Verrouiller après soumission, Fin après début) et **flux Power Automate** (FL_Approval, FL_Decision, FX03) | Tables > Règles d'entreprise ; Flux de cloud |
| Pages / formulaires | Application canvas **Gestion des ventes** (9 écrans) | Applications > Gestion des ventes |
| Rôles et permissions | **Rôles de sécurité** Dataverse (Commercial ventes, Responsable ventes, Admin ventes) + contrôle d'accès dans l'application par `varRole` | Solution > Rôles de sécurité |
| Web Services OData | **API Web Dataverse** (OData v4) | `docs/api-web.md` |
| Report | Écran **scrRapport** (état métier : demandes par statut, remise moyenne, relances ouvertes, objectif du mois) | Application > Rapport |
| Job queue (tâches planifiées) | Flux **planifié** FX03 - Relances auto (tous les jours à 08:00) | Flux de cloud |

**Accord de l'enseignant pour utiliser Dynamics 365 Sales à la place de NAV : à joindre (e-mail ou message).**

[À COMPLÉTER PAR L'ÉTUDIANT : date de l'accord et capture ou copie du message.]
