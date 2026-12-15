# Suivi automatique des factures

## Présentation

Ce workflow met automatiquement à jour le statut des factures enregistrées dans Google Sheets.

Chaque jour à 8h, il vérifie les dates d'échéance et applique les règles suivantes :

- Échéance aujourd'hui ou à venir : À payer
- Échéance dépassée : En retard
- Statut Payée : conservé

Aucun email ni rappel automatique n'est envoyé.

## Prérequis

- Un compte n8n
- Un compte Google
- Un Google Sheets contenant un onglet nommé `Factures`

## Structure du tableau

Les colonnes doivent respecter cet ordre :

| Colonne | Nom |
|---|---|
| A | ID |
| B | Numéro facture |
| C | Client |
| D | Montant |
| E | Date émission |
| F | Date échéance |
| G | Statut |

Chaque facture doit avoir un ID unique et une date d'échéance valide.

## Installation

1. Télécharge le fichier JSON.
2. Dans n8n, importe le workflow depuis le fichier.
3. Ouvre les deux nœuds Google Sheets.
4. Connecte ton compte Google.
5. Remplace l'identifiant du document par celui de ton propre Google Sheets.
6. Sélectionne l'onglet `Factures`.
7. Vérifie les paramètres des nœuds.
8. Exécute un test avant d'activer le workflow.

## Fonctionnement

Le workflow s'exécute automatiquement chaque jour à 8h.

Il lit les factures, compare leurs dates d'échéance à la date du jour, puis met à jour uniquement les statuts qui doivent changer.

Le statut `Payée` n'est jamais écrasé.

## Important

Ce workflow ne crée pas de factures, ne détecte pas les paiements bancaires et n'envoie aucune relance.

Pense à vérifier le fonctionnement avant de l'activer en production.
