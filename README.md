# Shopping Cart

Petite boutique en ligne front-end (HTML, CSS, JavaScript) avec un panier dynamique : ajout de produits, modification des quantités, suppression et calcul automatique du total.

## Fonctionnalités

- Affichage d'une liste de produits (nom, image, prix).
- **Ajout au panier** via le bouton « ADD TO CART ».
- Un produit déjà présent dans le panier n'est pas ajouté deux fois (une alerte est affichée).
- **Modification de la quantité** : une valeur invalide ou inférieure ou égale à 0 est remplacée par 1.
- **Suppression** d'un article avec le bouton « REMOVE ».
- **Total recalculé** automatiquement à chaque changement (arrondi à 2 décimales).
- Bouton **PURCHASE** : affiche une alerte et vide le panier.
- Interface responsive grâce à Bootstrap 4.5.

## Technologies

- HTML5
- CSS3 (`style.css`) + [Bootstrap 4.5.2](https://getbootstrap.com/) via CDN
- JavaScript natif, sans framework (`cart.js`)
- jQuery et Popper.js (chargés via CDN pour le composant de navigation Bootstrap)

## Structure du projet

```
.
├── index.html     # Page principale (produits + panier)
├── cart.html      # Fichier vide, non utilisé pour l'instant
├── cart.js        # Logique du panier
├── style.css      # Styles personnalisés
└── images/
    ├── iphone.jpg
    ├── kit iphone.jpg
    └── chargeur iphone.jpg
```

## Installation et lancement

Aucune installation n'est nécessaire.

```bash
git clone https://github.com/alaeddinebelhadjamor/Shopping-Cart-.git
cd Shopping-Cart-
```

Ouvrez ensuite `index.html` dans votre navigateur, ou lancez un petit serveur local :

```bash
python3 -m http.server 8000
# puis http://localhost:8000
```

Une connexion Internet est requise pour charger Bootstrap, jQuery et Popper depuis leurs CDN.

## Fonctionnement du code (`cart.js`)

| Fonction | Rôle |
|---|---|
| `ready()` | Branche les écouteurs d'événements une fois la page chargée |
| `addToCartClicked()` | Lit le titre, le prix et l'image du produit cliqué |
| `addItemToCart()` | Crée la ligne du panier (en évitant les doublons) |
| `quantityChanged()` | Valide la quantité saisie et met à jour le total |
| `removeCartItem()` | Supprime une ligne du panier |
| `updateCartTotal()` | Recalcule le total affiché |
| `purchaseClicked()` | Valide l'achat et vide le panier |

## Pistes d'amélioration

- Corriger les petites erreurs dans `index.html` : « Poducts » (titre), le bouton « ADD  CART » du premier produit (devrait être « ADD TO CART »), un espace parasite dans `chargeur iphone.jpg ` et un espace manquant avant `type="button"` sur le deuxième bouton.
- Remplacer `alert('Achter product')` par un message plus clair (« Merci pour votre achat ! »).
- Compléter ou supprimer `cart.html`, actuellement vide.
- Utiliser `textContent` plutôt que `innerHTML` pour construire les lignes du panier, afin d'éviter l'injection de HTML.
- Sauvegarder le panier dans `localStorage` pour le conserver après un rechargement.
- Renommer les images sans espaces (`kit-iphone.jpg`) et ajouter des attributs `alt`.
- Le lien « Cart » de la barre de navigation n'affiche pas encore le nombre d'articles.
- Les liens « About » et « Products » ne pointent vers rien (`href="#"`).

## Auteur

[alaeddinebelhadjamor](https://github.com/alaeddinebelhadjamor)
