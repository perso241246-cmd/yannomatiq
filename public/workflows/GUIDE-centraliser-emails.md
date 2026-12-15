# Guide d'installation — Centraliser les demandes de contact

Ce workflow permet de recevoir des demandes via un formulaire n8n et de les enregistrer automatiquement dans un Google Sheets.

## 1. Prérequis

Avant de commencer, vous devez disposer de :

- Un compte n8n fonctionnel.
- Un compte Google.
- Un Google Sheets dans lequel enregistrer les demandes.

## 2. Importer le workflow

1. Téléchargez le fichier `centraliser-emails.json`.
2. Connectez-vous à votre instance n8n.
3. Ouvrez la section Workflows.
4. Cliquez sur le menu d'importation.
5. Sélectionnez le fichier JSON téléchargé.
6. Vérifiez que les différents nœuds apparaissent correctement.

## 3. Configurer le formulaire

Ouvrez le nœud **Demande de contact**.

Vous pouvez personnaliser le titre du formulaire en remplaçant « Exemple » par un titre adapté à votre activité.

Le formulaire contient cinq champs :

| Champ | Obligatoire |
|---|---|
| Nom | Oui |
| Email | Oui |
| Téléphone | Non |
| Entreprise | Non |
| Besoin | Oui |

Vous pouvez modifier les intitulés selon vos besoins, mais si vous changez les noms des champs, vérifiez également les correspondances dans le nœud « Edit Fields ».

## 4. Préparer Google Sheets

1. Créez un nouveau Google Sheets.
2. Nommez l'onglet de votre choix `Prospects`.
3. Connectez-vous à votre compte Google depuis les nœuds Google Sheets dans n8n.

Les deux nœuds Google Sheets doivent utiliser le même document et le même onglet.

### Colonnes à créer

Créez les colonnes suivantes sur la première ligne :

- ID
- Date réception
- Nom
- Email
- Téléphone
- Entreprise
- Besoin
- Statut

Respectez les intitulés pour conserver la correspondance avec le workflow.

## 5. Renseigner les informations Google Sheets

Le fichier JSON contient des valeurs provisoires à remplacer.

Dans chacun des deux nœuds Google Sheets :

1. Ouvrez le paramètre Document.
2. Sélectionnez votre propre document Google Sheets.
3. Sélectionnez l'onglet `Prospects`.
4. Vérifiez que les identifiants Google sont bien connectés.

Les deux nœuds doivent pointer vers le même document et le même onglet.

## 6. Tester le workflow

Avant de l'utiliser réellement :

1. Enregistrez le workflow.
2. Lancez un test depuis n8n.
3. Ouvrez le formulaire généré.
4. Envoyez une demande fictive.
5. Vérifiez que les informations apparaissent dans Google Sheets.
6. Vérifiez le comportement lorsqu'une adresse email existe déjà.

Si les données ne remontent pas, vérifiez les connexions Google, le document sélectionné et les intitulés des colonnes.

## 7. Mettre en production

Lorsque le test fonctionne :

1. Activez le workflow dans n8n.
2. Copiez l'URL de production du formulaire.
3. Partagez cette URL avec vos prospects ou intégrez-la à votre site.

**Important :** chaque utilisateur doit connecter ses propres comptes Google et configurer son propre document. Ne partagez jamais vos identifiants de connexion.

---

Workflow gratuit fourni par **Yannomatiq**.

Pour une adaptation à votre activité, des fonctionnalités supplémentaires ou une automatisation plus avancée, vous pouvez nous contacter depuis [Yannomatiq](https://yannomatiq.pages.dev/#contact).
