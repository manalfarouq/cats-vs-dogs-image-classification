# Cats vs dogs : les limites d'un réseau dense

Premier essai de classification d'images : distinguer un chat d'un chien avec un réseau de neurones entièrement connecté, sans convolution.

## Résultats

Après 10 époques, avec 22 707 images d'entraînement et 2 252 de validation :

| Mesure | Entraînement | Validation |
|---|---|---|
| Exactitude | 63,4 % | 52,6 % |

En validation, le modèle ne fait presque pas mieux que le hasard. C'est l'enseignement du projet : aplatir une image de 64 × 64 pixels en un long vecteur fait perdre la position des formes. La suite logique est un réseau convolutif, utilisé dans [Classification d'images avec un CNN](https://github.com/manalfarouq/Classification-d-Images-avec-un-Reseau-Neuronal).

## Démarrage

```bash
git clone https://github.com/manalfarouq/cats-vs-dogs-image-classification.git
cd cats-vs-dogs-image-classification
pip install tensorflow matplotlib jupyter
jupyter notebook chien_chat.ipynb
```

Les images ne sont pas versionnées : les placer dans `data/train` et `data/validation`, avec un sous-dossier par classe.
