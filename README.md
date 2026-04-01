# TP Pratique DevOps — Git & Docker

## Contexte
Mise en place d'une approche DevOps pour une entreprise e-commerce souhaitant deployer plus rapidement, reduire les bugs et ameliorer la collaboration.

## Outils utilises
- **Git** : versioning et gestion des branches
- **Docker** : conteneurisation de l'application
- **CI/CD** : pipeline automatise avec script bash + Git hook

## Structure du projet
- index.html : page web du site e-commerce
- Dockerfile : configuration du conteneur nginx
- ci.sh : script de pipeline CI/CD automatise

## Etapes realisees
1. Initialisation du projet Git + premier commit
2. Travail en branches (feature/panier) + merge
3. Conteneurisation avec Docker (nginx:alpine)
4. Simulation pipeline CI/CD automatise
5. Questions de reflexion sur DevOps

## Lancer le projet
docker build -t monsite-devops .
docker run -d -p 8080:80 monsite-devops

## Acces au site
http://localhost:8080
