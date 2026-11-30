# Compte rendu TP PetitPanier — KOUAKOU / EBOKE

Systèmes utilisés : macOS (Terminal et Visual Studio Code, Docker Desktop)

## Palier 1
1.1 : Le bloc Client est la commande docker que l'on tape, le bloc Server est le moteur (Docker Desktop) qui construit les images et fait tourner les conteneurs. Un bloc Server absent signifie que Docker Desktop n'est pas lancé.
1.2 : Dans -p 8080:80, 8080 est le port de ma machine (le Mac) et 80 le port du conteneur.
1.3 : L'image est un modèle figé, le conteneur en est une instance qui tourne. Après docker rm, le conteneur a disparu mais l'image nginx:alpine est restée.

## Palier 2
2.2 : Non, EXPOSE 8080 ne suffit pas. Il documente seulement le port d'écoute du conteneur sans le publier sur la machine. Il faut publier le port au lancement avec -p 8080:8080.

2.3 : Le point final de docker build indique le contexte de construction, c'est-à-dire le dossier envoyé à Docker (il contient index.html et le Dockerfile). On utilise -p 8080:8080 et non -p 8080:80 car l'image nginx-unprivileged écoute sur le port 8080 dans le conteneur, alors que nginx:alpine écoutait sur le port 80.

2.4 : Après le build, la page affichait encore la 1.0 car un conteneur est créé à partir d'une image figée : construire une nouvelle image ne modifie pas un conteneur déjà lancé. Commandes utilisées : docker build -t petitpanier:2.0 . puis docker rm -f petitpanier et docker run --name petitpanier -d -p 8080:8080 petitpanier:2.0.

## Palier 3
3.2 :
3.3 :

## Palier 4
4.1 :
4.2 :
4.3 :

## Palier 5
5.1 :
5.2 :
5.3 :

## Palier 6 — tableau de diagnostic
| Panne | Symptôme | Hypothèse | Commande de preuve et résultat | Correction |
|---|---|---|---|---|
| promo-1 | | | | |
| promo-2 | | | | |
| promo-3 | | | | |

6.2 (--previous) :
6.3 (pourquoi Running mais inaccessible) :

## Palier 7
| Étape | Commande | Si échec |
|---|---|---|
| build | | |
| test | | |
| publish | | |
| deploy | | |

7.1 :
Workflow n8n :

## Défis réalisés