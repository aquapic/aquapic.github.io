# Aquapic – Promotion pour les salariés des entreprises du quartier

Page web au format téléphone qui présente une réduction de **40 % sur les cours de piscine** pour les salariés des entreprises voisines. Elle est conçue pour être ouverte en scannant un **QR code**.

## Contenu du projet

```
├── index.html   La page (structure et textes)
├── style.css    L'apparence (couleurs, mise en page)
├── script.js    Le compte à rebours de l'offre et la protection des images
└── README.md    Ce fichier
```

Les quatre fichiers doivent rester **dans le même dossier**, avec ces noms exacts.

## Voir le site sur son ordinateur

1. Ouvrir le dossier dans **VS Code** (Fichier → Ouvrir un dossier).
2. Installer l'extension **Live Server** (Ritwick Dey).
3. Clic droit sur `index.html` → **Open with Live Server**.

Sans extension : double-cliquer sur `index.html` pour l'ouvrir dans le navigateur, puis actualiser avec `F5` après chaque modification.

## Mettre le site en ligne (GitHub Pages)

1. Créer un dépôt **public** sur [github.com](https://github.com).
2. **Add file → Upload files**, déposer les fichiers du projet, puis **Commit changes**.
3. Aller dans **Settings → Pages**, choisir **Deploy from a branch**, branche **main**, dossier **/ (root)**, puis **Save**.
4. Après une à deux minutes, l'adresse du site apparaît en haut de la page :
   `https://votre-pseudo.github.io/nom-du-depot/`

## Créer le QR code

1. Copier l'adresse du site obtenue à l'étape précédente.
2. La coller dans un générateur de QR code gratuit et télécharger l'image.
3. **Tester avec un téléphone avant d'imprimer.**

## Modifier le contenu

| Je veux changer… | Où |
|---|---|
| La date de fin de l'offre | `index.html` : le texte « 31 JANVIER 2027 **et** l'attribut `data-fin="2027-01-31"` (format année-mois-jour). Le compte à rebours lit uniquement l'attribut. |
| Le numéro de téléphone | `index.html`, en bas : le lien `tel:+33660465756` **et** le texte du bouton |
| La piscine concernée | `index.html`, section « Où notre offre est disponible ? » |
| Le pourcentage de réduction | `index.html`, dans le bloc `.promo` et dans le titre de la page `<title>` |
| Les couleurs | `style.css`, en haut du fichier, dans `:root` |
| Une photo | `index.html`, l'attribut `src` de la balise `<img>` de la carte concernée |

### Ajouter ses propres photos

Déposer la photo dans le dossier du projet, puis remplacer l'adresse dans `index.html` :

```html
<img src="ma-photo.jpg" alt="Description de la photo">
```

Toutes les photos sont affichées au format 4:3, rognées au centre si besoin.

## Remarques

- Les photos des cartes et l'image d'en-tête sont chargées depuis `aquapic.fr`. Si une adresse change sur le site, la photo disparaît : `script.js` affiche alors un fond bleu clair à la place. Pour éviter ce risque, télécharger les photos et les placer dans le projet.
- La police (Poppins) est chargée depuis Google Fonts : elle nécessite une connexion internet.
- Sur ordinateur, la page s'affiche dans une colonne étroite centrée, pour simuler un téléphone.

## Contact

Aquapic – [aquapic.fr](https://aquapic.fr)
