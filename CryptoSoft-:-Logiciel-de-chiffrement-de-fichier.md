# Présentation

CryptoSoft est un logiciel dédié au chiffrement de fichiers, utilisant l'algorithme XOR bit par bit avec une clé d'au moins 64 bits. Son objectif principal est de permettre à l'utilisateur de chiffrer ses fichiers selon ses besoins spécifiques.

# Installation

Vous retrouverez le logiciel CryptoSoft dans le lien suivant : [CryptoSoft](https://github.com/pirinthikaa/CryptoSoft/releases/tag/V1.1)

# Utilisation

Pour utiliser CryptoSoft, il vous suffit de lancer la commande suivante dans le répertoire principal via l'interface de ligne de commande :
`cryptosoft.exe fichier_liste répertoire_destination`

# Fonctionnalités

La version déployée de CryptoSoft pour EasySave permet d'utiliser une liste de fichiers en tant que source, où chaque chemin de fichier contenu dans cette liste sera chiffré. Les fichiers chiffrés sont tous stockés dans une répertoire précis.

# Interface de l'utilisateur

L'utilisateur dispose d'une interface en ligne de commande pour interagir avec le logiciel.

# Chiffrement XOR

Le chiffrement XOR (ou "ou exclusif") est une méthode de chiffrement utilisée en cryptographie qui consiste à combiner chaque bit du texte en clair avec un bit de clé, généralement de la même longueur, en utilisant l'opération logique XOR.

Voici comment fonctionne le chiffrement XOR :

- Pour chaque bit du texte en clair, on applique l'opération XOR avec le bit correspondant de la clé. L'opération XOR produit 1 si les bits sont différents et 0 s'ils sont identiques.
- L'opération XOR est réversible, ce qui signifie que si on réapplique la même clé à la sortie chiffrée, on retrouve le texte en clair. Cependant, si la clé est modifiée, il est très difficile de retrouver le texte en clair sans la clé correcte.

