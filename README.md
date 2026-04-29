# Documentation API B2B - Grossiste IPTV 📡

Bienvenue sur le dépôt officiel de la documentation technique pour les revendeurs [Grossiste IPTV France](https://grossisteiptv.com/).

Ce dépôt contient les spécifications de base pour se connecter à notre infrastructure B2B via l'API standard Xtream Codes. Notre architecture est conçue pour garantir une stabilité maximale (technologie Anti-FAI) à vos clients finaux.

## 🚀 Prérequis

Pour utiliser cette API, vous devez posséder un compte revendeur actif sur notre [Panel IPTV B2B](https://grossisteiptv.com/panel-iptv/). 
Si vous n'êtes pas encore partenaire, vous pouvez consulter nos [Tarifs de Crédits IPTV en Gros](https://grossisteiptv.com/tarifs-grossiste-iptv/) pour démarrer votre activité.

## 🔑 Authentification (Xtream Codes API)

L'authentification s'effectue via des requêtes HTTP GET standard. Vous devez utiliser le DNS serveur fourni dans votre panel, accompagné du `username` et `password` du client généré.

**Format de base :**
```http
[http://serveur-dns.com](http://serveur-dns.com):port/player_api.php?username=VOTRE_USER&password=VOTRE_PASSWORD
📡 Endpoints Principaux
1. Vérification du compte et expiration
Permet de récupérer les informations de l'abonnement du client (date d'expiration, connexions max).

HTTP
GET /player_api.php?username=USER&password=PASS
2. Récupérer le catalogue Live TV (Catégories)
HTTP
GET /player_api.php?username=USER&password=PASS&action=get_live_categories
3. Récupérer le catalogue VOD (Films)
HTTP
GET /player_api.php?username=USER&password=PASS&action=get_vod_categories
🛠️ Support Technique
En tant que fournisseur d'infrastructure, nous n'intervenons pas directement auprès de vos clients finaux. Cependant, notre équipe technique est à la disposition exclusive de nos revendeurs.

Devenir partenaire : Devenir Revendeur IPTV

Contact Support : Via le bouton WhatsApp sur votre panel de gestion.
