# Garage Valmont Automobiles

Page d'accueil servie par Nginx, avec une base PostgreSQL, via Docker Compose.

## Prérequis
- Git
- Docker Desktop (démarré)

## Installation
1. Cloner le dépôt :
   ```bash
   git clone https://github.com/tsunshun-fr/Garage-Valmont-Automobiles-app
   cd Garage-Valmont-Automobiles-app
   ```
2. Copier le fichier d'environnement, puis renseigner ses valeurs dans `.env` :
   ```bash
   cp .env.example .env
   ```
   Sous l'invite de commandes Windows (cmd) : `copy .env.example .env`
3. Lancer les services :
   ```bash
   docker compose up -d
   ```
4. Ouvrir http://localhost:8080

Arrêt : `docker compose down`

## Liens
- [Tableau Trello](https://trello.com/invite/b/6b23e6d0ee58555ad1cc376f/ATTI8b671ab099db0bfa10c49bb2f16d3787D56844D1/ccp1-ccp2-garage-valmont-automobiles)
- [Fichier Figma](https://www.figma.com/design/8b0K6sQPDOD4hr73pFQze0/Projet-docker?node-id=1-6&t=udGu7PpkUvlP14mC-1)