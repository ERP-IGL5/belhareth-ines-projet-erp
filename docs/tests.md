# Tests

Statuts : **OK** = vérifié réellement ; **KO** = échec constaté ; **Non testé** = pas encore exécuté.
Règle : on ne marque « OK » que ce qui a été vérifié (historique d'exécution, données ou écran).

## 1. Flux Power Automate

| Id | Scénario | Rôle | Étapes | Résultat attendu | Résultat obtenu | Statut | Preuve |
|---|---|---|---|---|---|---|---|
| F1 | Cause du non-envoi d'e-mail (flux 1 et 2) | – | Lire l'historique d'exécution du 14/12 à 19:01 | – | La condition comparait le statut au texte « 123 290 002 » au lieu du nombre 123290002 : condition toujours fausse. Corrigé (valeurs numériques). Flux 1 : filtre `ib_role eq 'Responsable'` corrigé en `ib_role eq 123290001`. | Corrigé | Historique d'exécution du flux FL_Decision_Demande_Remise |
| F2 | Soumission d'une demande → e-mail « à valider » | Commercial | Soumettre une demande en Brouillon | E-mail reçu | Non vérifié après la correction | Non testé | [CAPTURE À AJOUTER] |
| F3 | Approbation → e-mail de décision | Responsable | Approuver une demande Soumise | E-mail « traitée », décision Approuvée | Non vérifié après la correction | Non testé | [CAPTURE À AJOUTER] |
| F4 | Rejet → e-mail de décision avec commentaire | Responsable | Rejeter avec commentaire | E-mail avec décision Rejetée et commentaire | Non vérifié | Non testé | [CAPTURE À AJOUTER] |
| F5 | FX03 – création des relances | Système | Exécution manuelle (Tester > Manuellement) le 14/12/2026 | Relances pour les devis envoyés depuis plus de 7 jours sans relance ouverte | 4 relances créées (Devis 4, 5, 7, 8 ; Niveau 1, E-mail, À faire) | OK | Table Relance client (lignes « Relance automatique » du 14/12/2026) |
| F6 | FX03 – devis avec relance ouverte | Système | Même exécution | Devis 6 ignoré (relance « Envoyée ») | Devis 6 ignoré | OK | Table Relance client |
| F7 | FX03 – devis récents | Système | Même exécution | Devis 1, 2, 3 ignorés (envoyés le 10/12, moins de 7 jours) | Ignorés | OK | Table Relance client |
| F8 | FX03 – pas de doublon | Système | Exécuter FX03 une 2ᵉ fois (15/12/2026 02:39) | 0 nouvelle relance | Exécution « Réussi » (2 s) ; toujours 8 relances, aucune nouvelle | OK | Historique d'exécution de FX03 + table Relance client |
| F9 | FX03 – e-mail par relance créée | Système | Exécution de FX03 | 1 e-mail par relance | Aucune relance créée le 15/12, donc aucun e-mail attendu : envoi non vérifié | Non testé | – |

## 2. Application Power Apps

| Id | Scénario | Rôle | Étapes | Résultat attendu | Résultat obtenu | Statut | Preuve |
|---|---|---|---|---|---|---|---|
| A1 | Créer et enregistrer une demande | Commercial | Demandes > + Nouvelle demande > saisir > Enregistrer | Notification « Demande enregistrée », statut Brouillon | | Non testé | |
| A2 | Soumettre | Commercial | Ouvrir la demande > Soumettre | Statut Soumise, bouton Enregistrer désactivé | | Non testé | |
| A3 | Supprimer une demande en Brouillon | Commercial | Supprimer > fenêtre de confirmation > Oui, supprimer | Demande supprimée | | Non testé | |
| A4 | Accès refusé | Commercial | Ouvrir Relances / Objectifs / Rapport (si le bouton est visible) | Message « Accès réservé » et retour à l'accueil | | Non testé | |
| A5 | Approuver | Responsable | À approuver > choisir > Approuver | Statut Approuvée, date de décision, commentaire enregistré | | Non testé | |
| A6 | Rejeter sans commentaire | Responsable | Rejeter avec la zone vide | Erreur « Un commentaire est obligatoire pour un rejet » | | Non testé | |
| A7 | Rejeter avec commentaire | Responsable | Saisir un commentaire > Rejeter | Statut Rejetée | | Non testé | |
| A8 | Créer une relance | Admin ventes | Relances > + Nouvelle relance > choisir devis et compte > Enregistrer | Relance créée, Numéro « Relance manuelle » | | Non testé | |
| A9 | Clôturer une relance | Admin ventes | Bouton Clôturer | La relance disparaît de la liste | | Non testé | |
| A10 | Supprimer une relance | Responsable | Ouvrir la relance créée en A8 > Supprimer | Relance supprimée | | Non testé | |
| A11 | Créer un objectif | Responsable | Objectifs > + Nouvel objectif > saisir > Enregistrer | Objectif visible avec la jauge | | Non testé | |
| A12 | Règle « Fin après début » | Responsable | Fin période avant Début période > Enregistrer | Message d'erreur de la règle métier, rien n'est enregistré | | Non testé | |
| A13 | Rapport | Responsable | Accueil > Rapport | Indicateurs et barres par statut | | Non testé | |

## 3. Vérifications statiques déjà faites (15/12/2026)

| Id | Vérification | Résultat | Statut |
|---|---|---|---|
| S1 | Vérificateur d'application après la refonte | 0 erreur de formule, 7 avertissements de délégation (scrListe, scrRelances, scrRapport) | OK |
| S2 | Rendu des écrans dans le Studio (scrAccueil, scrListe, scrValidation, scrRelances, scrFormulaire, scrRapport) | Conforme (vu à l'écran) | OK |
| S3 | Publication de l'application | Publiée le 15/12/2026 à 02:20 (heure locale) | OK |

| S4 | Liste déroulante Devis (scrFormulaire) | Vide (lignes sans texte) avec `Choices()` ; corrigée avec `Sort(Quotes; Name)` : Devis 1 à 8 affichés en aperçu | OK |
