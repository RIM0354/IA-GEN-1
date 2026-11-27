# Activité pratique — Bases de PyTorch

TP d'IA générative : prise en main de PyTorch, des tenseurs jusqu'à un réseau convolutif sur MNIST.

Le notebook [`Activite_pratique_Bases_de_Pytorch.ipynb`](Activite_pratique_Bases_de_Pytorch.ipynb) est complété :
chaque cellule de code est précédée d'un commentaire explicatif, et les réponses aux questions sont rédigées.

## Contenu

1. Tenseurs, `device`, Autograd, `nn.Linear`, `nn.Module`, fonctions d'activation, loss, optimiseurs, boucle d'apprentissage, `train()`/`eval()`, `Dataset`/`DataLoader`
2. Partie pratique 1 : régression linéaire
3. Partie pratique 2 : classification binaire et frontière de décision
4. Exercice 1 : prédiction du salaire (régression linéaire multiple)
5. Exercice 3 : classification des fleurs Iris
6. Exercice 2 : classification MNIST avec un MLP
7. Exercice 4 : classification MNIST avec un CNN

## Installation

```bash
pip install -r requirements.txt
jupyter notebook Activite_pratique_Bases_de_Pytorch.ipynb
```

`torchviz` nécessite aussi Graphviz (`apt install graphviz` ou `brew install graphviz`).
