# Cahier des charges

## 1. Contexte
Une équipe commerciale utilise Dynamics 365 Sales pour gérer ses clients (comptes) et ses devis. Les commerciaux accordent des remises pour conclure des ventes, et les devis envoyés doivent être relancés.

Le sujet initial demandait Dynamics NAV ; le projet est réalisé sur **Dynamics 365 Sales** (Dataverse + Power Apps + Power Automate) avec l'accord de l'enseignant.

## 2. Problème
- Les remises ne sont pas tracées ni validées : n'importe quel pourcentage peut être accordé.
- Le responsable n'est pas informé des demandes, et le commercial n'est pas informé de la décision.
- Les devis envoyés ne sont pas relancés de manière systématique.
- Il n'existe pas d'indicateur simple sur les remises, les relances et les objectifs.

## 3. Objectifs
1. Centraliser les demandes de remise dans Dataverse.
2. Mettre en place un circuit de validation Commercial → Responsable.
3. Automatiser les notifications par e-mail.
4. Automatiser la création des relances.
5. Suivre les objectifs commerciaux.
6. Fournir un état métier (écran Rapport).

## 4. Périmètre
**Inclus** : demandes de remise, relances clients, objectifs commerciaux, consultation des devis et comptes existants (via les listes déroulantes), notifications e-mail, rapport à l'écran.

**Exclus** : création de devis complets (liste de prix et produits obligatoires dans Dynamics 365 Sales), facturation, Power BI, filtrage des données par utilisateur.

## 5. Acteurs
| Acteur | Description |
|---|---|
| Commercial | Prépare et soumet les demandes de remise |
| Responsable | Valide ou rejette les demandes, suit les objectifs et le rapport |
| Admin ventes | Traite les relances clients |
| Système (Power Automate) | Envoie les e-mails et crée les relances automatiques |

## 6. Exigences fonctionnelles
| Id | Exigence |
|---|---|
| EF1 | Le commercial crée une demande de remise liée à un devis, avec un pourcentage et un motif. |
| EF2 | Le commercial peut modifier ou supprimer une demande tant qu'elle est en Brouillon. |
| EF3 | Le commercial soumet la demande ; elle devient alors non modifiable. |
| EF4 | Le responsable voit la liste des demandes Soumises et peut les approuver ou les rejeter. |
| EF5 | Un rejet exige un commentaire. |
| EF6 | Un e-mail est envoyé quand une demande est soumise, puis quand elle est approuvée ou rejetée. |
| EF7 | Chaque jour, une relance est créée pour tout devis envoyé depuis plus de 7 jours qui n'a pas de relance ouverte. |
| EF8 | L'admin ventes et le responsable traitent les relances (créer, modifier, marquer Envoyée, clôturer, supprimer). |
| EF9 | Le responsable gère les objectifs commerciaux (créer, modifier, supprimer) et voit le taux de réalisation. |
| EF10 | Le responsable consulte un rapport : demandes par statut, remise moyenne, relances ouvertes, objectif du mois. |
| EF11 | Chaque utilisateur ne voit que les écrans autorisés pour son rôle. |

## 7. Exigences non fonctionnelles
- Interface en français, utilisable sur tablette (format paysage).
- Données stockées dans Dataverse (sécurité par rôles de sécurité).
- Pas de code personnalisé : uniquement des outils low-code (Power Fx, règles métier, Power Automate).
- Temps de réponse acceptable pour quelques centaines de lignes (avertissements de délégation acceptés pour ce volume).
- Aucune donnée réelle : données de test fictives.

## 8. Règles de gestion
| Id | Règle | Où elle est appliquée |
|---|---|---|
| RG1 | Une remise **supérieure à 10 %** doit être validée par le responsable. | Circuit de soumission / validation (écran scrValidation, flux FL_Approval). Le seuil exact est porté par la règle métier « Pourcentage valide » [À VÉRIFIER PAR L'ÉTUDIANT : condition exacte de la règle]. |
| RG2 | Un **rejet** exige un **commentaire**. | Application (bouton Rejeter) + règle métier « Commentaire obligatoire si rejet ». |
| RG3 | Une demande soumise est **verrouillée**. | Application (bouton Enregistrer désactivé hors Brouillon) + règle métier « Verrouiller après soumission ». |
| RG4 | Un devis envoyé depuis **plus de 7 jours** sans relance ouverte est **relancé**. | Flux planifié FX03 - Relances auto. |
| RG5 | La **fin de période** d'un objectif est **après le début**. | Règle métier « Fin après début » (Objectif commercial). |
| RG6 | Seuls le responsable et l'admin ventes peuvent supprimer une relance. | Application (Visible du bouton Supprimer de scrFormRelance). |
