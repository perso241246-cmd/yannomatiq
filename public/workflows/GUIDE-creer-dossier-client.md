# Guide d'installation — Créer un dossier client automatiquement

## 1. Prérequis

Avant de commencer, tu dois disposer de :

- Un compte n8n.
- Un compte Google.
- Google Drive et Google Sheets accessibles depuis ton compte.

## 2. Importer le workflow

1. Télécharge le fichier `creer-dossier-client.json`.
2. Ouvre ton espace n8n.
3. Crée un nouveau workflow.
4. Clique sur les trois points en haut à droite.
5. Sélectionne **Import from File**.
6. Choisis le fichier JSON téléchargé.

## 3. Connecter Google Drive

Les trois nœuds Google Drive créent automatiquement les sous-dossiers.

Pour chacun d'eux :

1. Ouvre le nœud.
2. Dans Credentials, sélectionne ou crée ta connexion Google Drive.
3. Autorise n8n à accéder à ton compte Google.

Le premier nœud crée le dossier principal du client. Les trois suivants créent les sous-dossiers Documents, Factures et Projects.

## 4. Préparer Google Sheets

Crée un nouveau Google Sheets avec un onglet nommé `Clients`.

Ajoute ces colonnes sur la première ligne :

| Colonne |
|---|
| ID |
| Date d'ajout |
| Nom |
| Email |
| Téléphone |
| Entreprise |
| Projet |
| Statut |
| Dossier Drive |

## 5. Connecter Google Sheets

1. Ouvre le nœud **Append row in sheet**.
2. Dans Credentials, connecte ton compte Google Sheets.
3. Sélectionne ton propre document Google Sheets.
4. Sélectionne l'onglet `Clients`.
5. Vérifie que les colonnes correspondent à celles de ton tableur.

## 6. Tester le workflow

1. Clique sur **Test workflow**.
2. Ouvre le formulaire généré par n8n.
3. Renseigne les informations d'un client fictif.
4. Envoie le formulaire.

Vérifie que :

- Un dossier `Nom - Entreprise` est créé dans Google Drive.
- Les sous-dossiers Documents, Factures et Projects sont présents.
- Une nouvelle ligne est ajoutée dans Google Sheets.

## 7. Activer le workflow

Une fois les tests réussis :

1. Enregistre le workflow.
2. Active-le dans n8n.
3. Ouvre le nœud **On form submission**.
4. Copie l'URL de production du formulaire.
5. Partage cette URL pour enregistrer tes nouveaux clients.

## Résultat

À chaque nouvelle soumission du formulaire, le workflow crée automatiquement un dossier client organisé dans Google Drive et ajoute ses informations dans Google Sheets.

**Important :** utilise tes propres comptes Google et ne partage jamais tes identifiants ou tes informations de connexion dans un workflow public.
