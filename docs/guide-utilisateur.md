# Guide utilisateur – application « Gestion des ventes »

Au démarrage, l'application lit votre rôle dans la table Utilisateurs applicatifs. L'accueil affiche « Bienvenue <nom> – rôle : <rôle> » et uniquement les tuiles autorisées. Chaque écran a un bouton **Retour** en haut à gauche.

## Commercial

1. Sur l'accueil, cliquez sur la tuile **Demandes** (elle indique le nombre de demandes en brouillon).
2. Dans **Demandes de remise**, filtrez avec la liste **Tous / Brouillon / Soumise / Approuvée / Rejetée / Appliquée** ou cherchez un numéro dans **Rechercher un numéro**. La pastille de couleur indique le statut (gris Brouillon, orange Soumise, vert Approuvée, rouge Rejetée, bleu Appliquée).
3. Cliquez sur **+ Nouvelle demande**.
4. Remplissez **Motif**, **Pourcentage** et **Devis**, puis cliquez sur **Enregistrer**. La demande est créée en Brouillon.
5. Pour la modifier : cliquez sur la demande dans la liste, changez les champs, **Enregistrer** (possible seulement en Brouillon).
6. Quand elle est prête : ouvrez-la et cliquez sur **Soumettre**. Elle passe en Soumise et n'est plus modifiable ; le responsable reçoit un e-mail.
7. Pour supprimer une demande en Brouillon : **Supprimer**, puis confirmez avec **Oui, supprimer** (ou **Non** pour annuler).
8. Vous recevez un e-mail quand le responsable a pris sa décision.

## Responsable

1. Sur l'accueil, cliquez sur **À approuver** (la tuile indique le nombre de demandes en attente).
2. Sélectionnez une demande dans la liste (numéro, remise, devis, motif).
3. Pour approuver : saisissez éventuellement un commentaire puis **Approuver** (bouton vert).
4. Pour rejeter : saisissez obligatoirement un commentaire puis **Rejeter** (bouton rouge). Sans commentaire, un message d'erreur s'affiche.
5. **Relances** : voir la partie Admin ventes (mêmes actions).
6. **Objectifs** : cliquez sur la tuile **Objectifs**.
   - La liste montre la cible, le réalisé, la période et une jauge (vert si l'objectif est atteint).
   - **+ Nouvel objectif** : saisissez Nom, Commercial, Début période, Fin période, Montant cible, Montant réalisé, puis **Enregistrer**. Une date de fin antérieure au début est refusée.
   - Cliquez sur un objectif pour le modifier ou le **Supprimer**.
7. **Rapport** : cliquez sur la tuile **Rapport** pour voir la remise moyenne, le nombre de relances ouvertes, l'objectif du mois et le nombre de demandes par statut.

## Admin ventes

1. Sur l'accueil, cliquez sur **Relances** (la tuile indique le nombre de relances ouvertes).
2. La liste montre les relances non clôturées, triées par date, avec une pastille de niveau (bleu 1, orange 2, rouge 3) et de statut.
3. **Envoyée** : marque la relance comme envoyée au client.
4. **Clôturer** : termine la relance ; elle disparaît de la liste.
5. **+ Nouvelle relance** : choisissez le **Devis** et le **Compte** (obligatoires), la date, le niveau, le canal et le statut, puis **Enregistrer**.
6. Cliquez sur une relance pour la modifier ou la **Supprimer**.
7. Les relances automatiques (Numéro « Relance automatique ») sont créées chaque matin à 08:00 pour les devis envoyés depuis plus de 7 jours.
