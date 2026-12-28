# Rapport de projet ERP
## Gestion des ventes : validation des remises et relances clients
### Dynamics 365 Sales – Power Apps – Power Automate



---

## 1. Introduction et contexte

Les entreprises commerciales accordent des remises pour conclure des ventes. Sans outil, ces remises sont décidées oralement : personne ne sait qui a accordé quoi, ni pourquoi. De même, les devis envoyés aux clients sont rarement relancés au bon moment.

Ce projet met en place, dans l'écosystème Microsoft Dynamics 365, un petit module de gestion des ventes qui :
- trace chaque demande de remise sur un devis ;
- la fait valider par un responsable ;
- informe automatiquement les personnes concernées par e-mail ;
- crée automatiquement des relances pour les devis sans réponse ;
- suit les objectifs commerciaux et fournit un état de synthèse.

**Périmètre.** Demandes de remise, relances clients, objectifs commerciaux, consultation des devis et comptes, notifications, rapport à l'écran. La création complète de devis (produits, liste de prix) et la facturation sont hors périmètre.

**Rôles.** Commercial, Responsable, Admin ventes (voir section 2).

**Choix de la plateforme.** Le sujet demandait Dynamics NAV. Le projet utilise Dynamics 365 Sales (plateforme Dataverse), **avec l'accord de l'enseignant**. La correspondance entre les exigences NAV et la solution est donnée en section 4.5.

## 2. Analyse des besoins

### 2.1 Acteurs
| Acteur | Besoin principal |
|---|---|
| Commercial | Demander une remise rapidement et savoir si elle est acceptée |
| Responsable | Contrôler les remises, suivre les objectifs, avoir une vue d'ensemble |
| Admin ventes | Savoir quels devis relancer et suivre les relances |
| Système | Notifier et créer les relances sans intervention humaine |

### 2.2 Règles de gestion
1. Une remise **supérieure à 10 %** doit être validée par le responsable.
2. Un **rejet** doit être accompagné d'un **commentaire**.
3. Une demande **soumise** est **verrouillée** (plus modifiable par le commercial).
4. Un devis envoyé depuis **plus de 7 jours** sans relance ouverte doit être **relancé**.
5. La **fin de période** d'un objectif doit être **après le début**.

### 2.3 Exigences
Les exigences fonctionnelles (EF1 à EF11) et non fonctionnelles sont détaillées dans `docs/cahier-des-charges.md`.

## 3. Modélisation

### 3.1 Cas d'utilisation
[INSÉRER L'IMAGE du diagramme de cas d'utilisation exporté depuis `docs/modelisation.md`]

Le commercial crée, modifie, soumet et supprime ses demandes. Le responsable approuve ou rejette, gère les relances et les objectifs, et consulte le rapport. L'admin ventes traite les relances. Le système envoie les e-mails et crée les relances automatiques.

### 3.2 Processus
[INSÉRER L'IMAGE du processus (un couloir par rôle)]

Le processus central est : Brouillon → Soumise → (Approuvée | Rejetée) → Appliquée. Chaque changement de statut vers Soumise, Approuvée ou Rejetée déclenche un e-mail. En parallèle, un processus planifié crée chaque jour les relances.

### 3.3 Modèle de données
[INSÉRER L'IMAGE du diagramme entité-association]

Un compte possède des devis. Un devis peut avoir plusieurs demandes de remise et plusieurs relances. Un objectif commercial est attribué à un utilisateur Dynamics (commercial).

## 4. Réalisation Dynamics 365 Sales (Dataverse)

### 4.1 Tables personnalisées
| Table | Colonnes principales |
|---|---|
| Demande de remise | Numéro, Devis, Pourcentage, Motif, Statut demande (5 choix), Commentaire responsable, Date de décision |
| Relance client | Numéro, Devis, Compte, Date de relance, Niveau (1 à 3), Canal (Téléphone / E-mail), Statut relance (À faire / Envoyée / Clôturée) |
| Objectif commercial | Nom, Commercial, Début période, Fin période, Montant cible, Montant réalisé |
| Utilisateur applicatif | Nom, E-mail, Rôle |

Une colonne **Date d'envoi** a été ajoutée à la table standard **Quote** (devis) pour permettre le calcul des relances.

### 4.2 Règles métier
Quatre règles d'entreprise sont actives : Pourcentage valide, Commentaire obligatoire si rejet, Verrouiller après soumission, Fin après début. Elles s'exécutent côté serveur et protègent les données même si l'application est contournée.
[À COMPLÉTER PAR L'ÉTUDIANT : condition et action de chaque règle, avec une capture de l'éditeur.]

### 4.3 Rôles de sécurité
Trois rôles : Commercial ventes, Responsable ventes, Admin ventes.
[À COMPLÉTER PAR L'ÉTUDIANT : tableau des privilèges par table, capture.]

### 4.4 API Web Dataverse
Les données sont accessibles en OData v4 à l'adresse `https://<ORG>.crm4.dynamics.com/api/data/v9.2/<jeu d'entités>`. La procédure est décrite dans `docs/api-web.md`.
[CAPTURE À AJOUTER : réponse JSON]

### 4.5 Correspondance avec Dynamics NAV
3 objets NAV = 3 tables Dataverse ; paramétrage = données de base ; codeunits = règles métier et flux ; rôles et permissions = rôles de sécurité ; Web Services OData = API Web Dataverse ; Report = écran de rapport (détail : `docs/equivalences-nav.md`).

## 5. Réalisation Power Apps

### 5.1 Écrans
L'application canvas « Gestion des ventes » comporte 9 écrans : scrAccueil, scrListe, scrFormulaire, scrValidation, scrRelances, scrFormRelance, scrObjectifs, scrFormObjectif, scrRapport.

Tous les écrans partagent :
- le même en-tête (bandeau bleu, titre, nom et rôle de l'utilisateur) ;
- un bouton Retour en haut à gauche ;
- une palette de 3 couleurs (bleu pour les actions, rouge pour supprimer et rejeter, vert pour approuver) ;
- des marges de 40 px et des tailles relatives à l'écran (`Parent.Width`).

Les statuts sont affichés sous forme de **pastilles colorées**.
[CAPTURES À AJOUTER : un écran par rôle]

### 5.2 Variables et gestion des rôles
Au démarrage (`App.OnStart`), l'application cherche l'utilisateur connecté dans Utilisateurs applicatifs par son e-mail (`User().Email`) et stocke son rôle dans `varRole`. La propriété `Visible` des tuiles de l'accueil dépend de `varRole`. Chaque écran réservé vérifie aussi le rôle à l'ouverture et renvoie vers l'accueil grâce à un minuteur, car `Navigate` est interdit dans `OnVisible`.

### 5.3 Formules clés
- **Soumettre** : `Patch` du statut à « Soumise ».
- **Rejeter** : refus si le commentaire est vide, sinon `Patch` du statut, du commentaire et de la date.
- **Relance** : `Patch` avec `Defaults()` pour une création. La colonne primaire obligatoire reçoit « Relance manuelle ».
- **Objectif** : ratio Réalisé / Cible protégé contre la division par zéro.
- **Rapport** : collection `colStats` calculée dans `OnVisible` avec `ClearCollect` et `CountRows(Filter(...))` pour chaque statut.

Les formules complètes figurent dans `docs/documentation-technique.md`.

## 6. Réalisation Power Automate

| Flux | Déclencheur | Logique |
|---|---|---|
| FL_Approval_Demande_Remise | Ligne Demande de remise modifiée (filtre sur Statut demande) | Condition Statut = Soumise → e-mail « à valider » |
| FL_Decision_Demande_Remise | Idem | Condition OU (Approuvée, Rejetée) → lecture du créateur → e-mail de décision |
| FX03 - Relances auto | Planifié, tous les jours à 08:00 | Liste des devis envoyés depuis plus de 7 jours → boucle → vérification d'absence de relance ouverte → création d'une relance + e-mail |

**Conditions et boucles.** Le filtre de colonnes du déclencheur évite les exécutions inutiles. FX03 utilise une boucle « Appliquer à chacun » et la fonction `length()` pour éviter les doublons.

**Erreurs.** La gestion des erreurs (Try/Catch avec « Configurer l'exécution après ») n'est pas implémentée. La méthode est décrite dans la documentation technique ; c'est une amélioration prévue.

**Problème rencontré et corrigé.** Les deux premiers flux n'envoyaient aucun e-mail. Les conditions comparaient le statut au texte « 123 290 001 » (avec des espaces, copié depuis l'interface française) alors que la colonne contient le nombre 123290001. La condition était donc toujours fausse. Elle compare maintenant des nombres. De même, le filtre `ib_role eq 'Responsable'` a été remplacé par `ib_role eq 123290001`, car une colonne de choix se filtre par sa valeur numérique.

## 7. Intégration entre les trois outils

```
Utilisateur ──▶ Power Apps ──(Patch / SubmitForm)──▶ Dataverse
                                                      │
                     (déclencheur « ligne modifiée ») ▼
                                                Power Automate ──▶ Outlook (e-mail)
                                                      ▲
                              (récurrence quotidienne)│──▶ Dataverse (nouvelles relances)
```

Power Apps n'appelle jamais les flux directement : c'est le changement de données dans Dataverse qui les déclenche. Ce couplage faible permet de modifier l'application sans toucher aux flux.

## 8. Tests
Le tableau complet se trouve dans `docs/tests.md`. Résultats vérifiés à ce jour :
- FX03 : 4 relances créées (Devis 4, 5, 7, 8). Devis 6 ignoré, car il a une relance « Envoyée ». Devis 1 à 3 ignorés, car envoyés depuis moins de 7 jours.
- Vérificateur d'application : 0 erreur, 7 avertissements de délégation.
- Application publiée.

[À COMPLÉTER PAR L'ÉTUDIANT : résultats des tests de l'application par rôle et des e-mails des flux 1 et 2 après correction.]

## 9. Difficultés rencontrées et solutions
| Difficulté | Solution |
|---|---|
| Le sujet exigeait Dynamics NAV, non disponible | Utilisation de Dynamics 365 Sales avec l'accord de l'enseignant ; tableau d'équivalence |
| Environnement d'essai (Sales Trial) : durée limitée, données de démonstration | Données de test fictives ; export de la solution à prévoir avant expiration |
| Formules en syntaxe française (`;` et `;;`) | Respect systématique ; saisie semi-automatique pour les noms de tables et de choix |
| Champ polymorphe Owner | Utilisation de « Créé par » à la place |
| Erreurs de publication pendant des imports en arrière-plan | Publier uniquement l'application, pas toutes les personnalisations |
| Avertissements de délégation | Acceptés pour ce volume de données |
| Colonne `ib_nouvellecolonne` obligatoire | C'est la colonne primaire (Numéro / Nom), au nom logique peu parlant. Elle est remplie automatiquement |
| E-mails jamais envoyés (flux 1 et 2) | Comparaison texte / nombre corrigée (section 6) |
| Démonstration avec un seul compte | Flux configurés pour envoyer à une seule adresse ; rôle changé temporairement dans Utilisateurs applicatifs |
| `Navigate` interdit dans `OnVisible` | Minuteur de garde sur les écrans réservés |
| Devis sans client : relances impossibles | Ajout d'un client (compte) sur les 8 devis de test |

[À COMPLÉTER PAR L'ÉTUDIANT : ressenti, temps passé.]

## 10. Bonus
**Réalisé** : écran de rapport (état métier) ; CRUD complet des relances et des objectifs dans l'application ; fenêtre de confirmation avant suppression ; pastilles de statut ; compteurs sur l'accueil ; relances automatiques planifiées.

**Non réalisé** : Power BI (non réalisé automatiquement, à faire par l'étudiant) ; gestion des erreurs des flux ; filtrage par utilisateur ; escalade des niveaux de relance ; écrans Devis et Clients en consultation.

## 11. Conclusion et perspectives
Le projet couvre le cycle complet d'une demande de remise, de sa création à la décision, avec notification automatique, ainsi que le suivi des relances et des objectifs. Il montre l'intégration de trois outils low-code autour de Dataverse.

Perspectives :
- filtrer les demandes par commercial connecté ;
- tableau de bord Power BI ;
- escalade automatique des relances (Niveau 2 puis 3) ;
- en production, envoyer l'e-mail à tous les utilisateurs de rôle Responsable (boucle sur la table) plutôt qu'à une adresse fixe ;
- gestion des erreurs (Try/Catch) dans les flux.

## 12. Annexes
- A. Ressources externes utilisées : [À COMPLÉTER PAR L'ÉTUDIANT]
- B. Tableaux de tests : `docs/tests.md`
- C. Documentation technique : `docs/documentation-technique.md`
- D. Guide utilisateur : `docs/guide-utilisateur.md`
