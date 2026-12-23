# Documentation technique

Environnement : **Sales Trial** – Solution : **VentesERP** – Préfixe : `ib_`.

## 1. Tables et colonnes

### Demande de remise (`ib_demandederemise`)
| Colonne | Nom logique | Type |
|---|---|---|
| Numéro (primaire) | ib_numero | Texte |
| Devis | ib_devis | Recherche → Quote |
| Pourcentage | ib_pourcentage | Décimal |
| Motif | ib_motif | Texte multiligne |
| Statut demande | ib_statutdemande | Choix : Brouillon 123290000, Soumise 123290001, Approuvée 123290002, Rejetée 123290003, Appliquée 123290004 |
| Commentaire responsable | ib_commentaireresponsable | Texte multiligne |
| Date de décision | ib_datededecision | Date et heure |

### Relance client (`ib_relanceclient`)
| Colonne | Nom logique | Type |
|---|---|---|
| Numéro (primaire, obligatoire) | ib_nouvellecolonne | Texte |
| Devis | ib_devis | Recherche → Quote (obligatoire pour l'application) |
| Compte | ib_compte | Recherche → Account (obligatoire pour l'application) |
| Date de relance | ib_datederelance | Date et heure |
| Niveau | ib_niveau | Choix : Niveau 1 / 2 / 3 (123290000-2) |
| Canal | ib_canal | Choix : Téléphone 123290000, E-mail 123290001 |
| Statut relance | ib_statutrelance | Choix : À faire 123290000, Envoyée 123290001, Clôturée 123290002 |

### Objectif commercial (`ib_canal`)
| Colonne | Nom logique | Type |
|---|---|---|
| Nom (primaire) | ib_nouvellecolonne | Texte |
| Commercial | ib_commercial | Recherche → User (systemuser) |
| Début période | ib_debutperiode | Date et heure |
| Fin période | ib_finperiode | Date et heure |
| Montant cible | ib_montantcible | Devise |
| Montant réalisé | ib_montantrealise | Devise |

### Utilisateur applicatif (`ib_utilisateurapplicatif`)
Nom (`ib_nom`), E-mail (`ib_email`), Rôle (`ib_role` : Commercial 123290000, Responsable 123290001, Admin ventes 123290002).

### Tables standard utilisées
- **Quote** : colonne ajoutée **Date d'envoi** (`ib_datedenvoi`) ; `customerid` = client.
- **Account** : clients.

## 2. Règles métier
| Nom | Table | Condition | Action |
|---|---|---|---|
| Pourcentage valide | Demande de remise | [À COMPLÉTER : condition exacte, voir l'éditeur de la règle] | [À COMPLÉTER] |
| Commentaire obligatoire si rejet | Demande de remise | Statut demande = Rejetée | Commentaire responsable obligatoire [À VÉRIFIER] |
| Verrouiller après soumission | Demande de remise | Statut demande ≠ Brouillon | Verrouille les champs [À VÉRIFIER] |
| Fin après début | Objectif commercial | Fin période < Début période | Message d'erreur [À VÉRIFIER] |

Les 4 règles sont actives (vérifié par l'API le 15/12/2026). Les conditions exactes doivent être recopiées depuis l'éditeur de règles (Tables > table > Règles d'entreprise).

## 3. Rôles de sécurité
Rôles présents dans la solution : **Commercial ventes**, **Responsable ventes**, **Admin ventes**.

| Table | Commercial ventes | Responsable ventes | Admin ventes |
|---|---|---|---|
| Demande de remise | [À COMPLÉTER] | [À COMPLÉTER] | [À COMPLÉTER] |
| Relance client | [À COMPLÉTER] | [À COMPLÉTER] | [À COMPLÉTER] |
| Objectif commercial | [À COMPLÉTER] | [À COMPLÉTER] | [À COMPLÉTER] |
| Quote / Account | [À COMPLÉTER] | [À COMPLÉTER] | [À COMPLÉTER] |

(Recopier depuis Solution > Rôles de sécurité > rôle > onglet des tables personnalisées.)

## 4. Application canvas « Gestion des ventes »

### Variables
| Variable | Type | Défini dans | Usage |
|---|---|---|---|
| varUser | globale | App.OnStart : `LookUp('Utilisateurs applicatifs', 'E-mail' = User().Email)` | Utilisateur connecté |
| varRole | globale | App.OnStart : `If(IsBlank(varUser), "Aucun", Text(varUser.Rôle))` | Visibilité et contrôle d'accès |
| varDemande | globale | Galerie de scrListe / bouton Nouvelle demande | Demande ouverte dans scrFormulaire |
| varRelance | globale | Galerie de scrRelances / bouton Nouvelle relance / Patch | Relance ouverte dans scrFormRelance |
| varObjectif | globale | Galerie de scrObjectifs / bouton Nouvel objectif / Patch | Objectif ouvert dans scrFormObjectif |
| varConfirm | contexte (scrFormulaire) | Bouton Supprimer | Affiche la fenêtre de confirmation |
| colStats | collection | scrRapport.OnVisible | Données du graphique |

`varRelance` et `varObjectif` reçoivent leur type par `Set(varRelance; ThisItem)` dans la galerie : aucune ligne n'a été ajoutée à App.OnStart.

### Écrans
| Écran | Rôle(s) | Contenu |
|---|---|---|
| scrAccueil | tous | Bienvenue + tuiles avec compteurs : Demandes (brouillons), À approuver (soumises), Relances (ouvertes), Objectifs, Rapport |
| scrListe | tous | Galerie galDemandes (filtre ddStatut + recherche txtRecherche), pastille de statut, « Aucune demande » |
| scrFormulaire | Commercial | Formulaire frmDemande (2 colonnes), pastille de statut, Enregistrer / Soumettre / Supprimer avec fenêtre de confirmation |
| scrValidation | Responsable | Galerie galAValider, commentaire, Approuver (vert) / Rejeter (rouge) |
| scrRelances | Responsable, Admin ventes | Galerie galRelances, pastilles niveau / statut, Envoyée / Clôturer, + Nouvelle relance |
| scrFormRelance | Responsable, Admin ventes | Création / modification / suppression d'une relance (Patch) |
| scrObjectifs | Responsable | Galerie galObjectifs avec jauge Réalisé / Cible |
| scrFormObjectif | Responsable | Création / modification / suppression d'un objectif (Patch) |
| scrRapport | Responsable | Indicateurs + barres par statut |

### Contrôle d'accès
Chaque écran réservé a un `OnVisible` qui affiche un avertissement, et un minuteur `tmrGarde…` (AutoStart = rôle non autorisé, Duration 100, OnTimerEnd = `Navigate(scrAccueil)`). Un minuteur est utilisé car `Navigate` est interdit dans `OnVisible`.

### Formules clés (syntaxe française)
Approbation (scrValidation) :
```
Patch('Demande de remise'; galAValider.Selected;
  {'Statut demande': 'Statut demande (Demande de remise)'.Approuvée;
   'Commentaire responsable': txtCommentaire.Text; 'Date de décision': Today()});;
Notify("Demande approuvée"; NotificationType.Success);; Reset(txtCommentaire)
```
Rejet : même Patch avec `.Rejetée`, précédé de `If(IsBlank(txtCommentaire.Text); Notify("Un commentaire est obligatoire pour un rejet"; NotificationType.Error); …)`.

Enregistrement d'une relance (scrFormRelance) :
```
Set(varRelance; Patch('Relance client'; If(IsBlank(varRelance); Defaults('Relance client'); varRelance);
  {Devis: cbDevisRel.Selected; Compte: cbCompteRel.Selected; 'Date de relance': dpDateRel.SelectedDate;
   Niveau: ddNiveauRel.Selected.Value; Canal: ddCanalRel.Selected.Value;
   'Statut relance': ddStatutRelForm.Selected.Value;
   Numéro: If(IsBlank(varRelance); "Relance manuelle"; varRelance.Numéro)}))
```
Un `Patch` est utilisé à la place d'un formulaire : la colonne primaire Numéro est obligatoire et n'est pas saisie par l'utilisateur.

Ratio d'un objectif (protégé contre la division par zéro) :
```
If(Coalesce(ThisItem.'Montant cible'; 0) = 0; 0; Coalesce(ThisItem.'Montant réalisé'; 0) / ThisItem.'Montant cible')
```

Pastille de statut :
```
Switch(Text(ThisItem.'Statut demande'); "Brouillon"; Gris; "Soumise"; Orange; "Approuvée"; Vert; "Rejetée"; Rouge; "Appliquée"; Bleu; Gris)
```

### Thème
Bleu foncé RGBA(31; 78; 121; 1) pour l'en-tête et les boutons, fond RGBA(244; 246; 250; 1), rouge RGBA(192; 0; 0; 1) pour Supprimer / Rejeter, vert RGBA(16; 124; 16; 1) pour Approuver / Clôturer. Police Open Sans, titres 24 gras, texte 14. En-tête de 80 px identique sur chaque écran, bouton Retour en haut à gauche (X 40, Y 20), marges de 40 px. Les largeurs principales utilisent `Parent.Width` / `Parent.Height`.

## 5. Flux Power Automate

### FL_Approval_Demande_Remise
- **Déclencheur** : Microsoft Dataverse « Lorsqu'une ligne est ajoutée, modifiée ou supprimée » ; type Modifié ; table Demande de remise ; étendue Organisation ; colonne filtrée `ib_statutdemande`.
- **Condition** : Statut demande = 123290001 (Soumise), comparé à un **nombre**.
- **Si oui** : Envoyer un e-mail (V2) à l'adresse de démonstration. Objet « Demande de remise n° [Numéro] à valider », corps avec pourcentage et motif.
- Version de production prévue : Répertorier les lignes Utilisateurs applicatifs avec `ib_role eq 123290001`, puis « Appliquer à chacun » et un e-mail par responsable.

### FL_Decision_Demande_Remise
- **Déclencheur** : identique.
- **Condition** : OU (Statut = 123290002 Approuvée ; Statut = 123290003 Rejetée).
- **Si oui** : Obtenir une ligne par ID (Users, ID = Créé par), puis Envoyer un e-mail (V2) : décision (`_ib_statutdemande_label`), commentaire, date de décision.

### FX03 - Relances auto
- **Déclencheur** : Récurrence, 1 jour, 08:00 (W. Central Africa Standard Time).
- **Répertorier les lignes Quotes** : `statecode ne 2 and statecode ne 3 and ib_datedenvoi lt @{addDays(utcNow(),-7)}`.
- **Boucle « Pour chaque devis »** :
  - Répertorier les relances du devis non clôturées (`_ib_devis_value eq <id> and ib_statutrelance ne 123290002`).
  - **Condition** : `length(...)` = 0 (aucune relance ouverte).
  - **Condition** : le client du devis est un compte (`account`).
  - **Ajouter une ligne** Relance client : Devis `quotes(<id>)`, Compte `accounts(<id>)`, Date `utcNow()`, Niveau 1, E-mail, À faire, Numéro « Relance automatique ».
  - Envoyer un e-mail de notification.

### Variables et gestion des erreurs
- Les flux n'utilisent pas de variables (Initialiser une variable) : les valeurs viennent directement du déclencheur et des sorties d'actions.
- **Gestion des erreurs : non implémentée.** Pour l'ajouter (modèle Try/Catch) : regrouper les actions dans une **Étendue** « Try », ajouter une seconde Étendue « Catch », puis sur « Catch » : ··· > **Configurer l'exécution après** > cocher « a échoué » et « a expiré ». Dans « Catch », envoyer un e-mail d'alerte avec `result('Try')`.

## 6. Jeu de données de test (lu dans Dataverse le 15/12/2026)

**Devis** : Devis 1 à Devis 8, tous en Brouillon (statecode 0), avec un client compte :
| Devis | Date d'envoi | Client |
|---|---|---|
| Devis 1 | 10/12/2026 | Sahara Logistique |
| Devis 2 | 10/12/2026 | Carthage Conseil |
| Devis 3 | 10/12/2026 | Medina Textile |
| Devis 4 | 05/12/2026 | Olivier Agro |
| Devis 5 | 05/12/2026 | Nour Énergie |
| Devis 6 | 28/11/2026 | Atlas Informatique |
| Devis 7 | 28/11/2026 | Delta Services |
| Devis 8 | 28/11/2026 | Horizon Bâtiment |

**Demandes de remise** :
| Numéro | Devis | % | Statut | Motif |
|---|---|---|---|---|
| 1001 | Devis 2 | 12 | Soumise | Volume important |
| 1002 | Devis 3 | 15 | Approuvée | Concurrence |
| 1003 | Devis 4 | 20 | Rejetée | Fin de série |
| 1004 | Devis 5 | 8 | Appliquée | Paiement comptant |
| 1008 | Devis 1 | 7 | Approuvée | Test agent |
| 1010 | Devis 6 | 15 | Soumise | zz |

**Relances** : 2 relances manuelles sur Devis 6 (Envoyée), 2 clôturées (Devis 7 Niveau 1, Devis 8 Niveau 3), 4 relances automatiques (Devis 4, 5, 7, 8 – À faire).

**Objectifs** : Objectif décembre 2026 (cible 50 000, réalisé 18 000), Objectif janvier 2027 (60 000), Objectif février 2027 (65 000). Les dates enregistrées s'étendent sur plusieurs années (ex. 11/01/2026 → 11/07/2028) : à corriger dans l'application.

**Utilisateurs applicatifs** : Karim Commercial, Leila Responsable, Omar Admin (adresses fictives `@exemple.com`) et le compte de l'étudiant.

## 7. Limites connues
- **Délégation** : 7 avertissements (CountRows / Filter / Sort sur Dataverse). Sans conséquence pour moins de 500 lignes.
- **Colonne primaire `ib_nouvellecolonne`** : nom logique peu parlant (non modifiable), obligatoire ; remplie par « Relance automatique » (FX03) ou « Relance manuelle » (application).
- **Nom logique `ib_canal`** pour Objectif commercial : historique, non modifiable.
- **E-mails** envoyés à une seule adresse pour la démonstration.
- **Filtrage par utilisateur non implémenté** : un commercial voit toutes les demandes.
- **Pas d'escalade** des niveaux de relance (FX03 crée toujours un Niveau 1).
- **Gestion des erreurs** des flux non implémentée.
- Le contrôle d'accès de l'application est complété par les rôles de sécurité Dataverse ; sans eux, un utilisateur pourrait accéder aux données par une autre voie.
