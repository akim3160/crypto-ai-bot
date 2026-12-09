# CRYPTO AI BOT V1

Application web installable (PWA) pour iPhone.

## Contenu
- `index.html` : interface, graphique TradingView intégré, récupération des bougies Binance et calcul indicatif BUY / SELL / HOLD.
- `manifest.webmanifest` : paramètres d'installation.
- `sw.js` : cache de l'interface.
- `icon.svg` : icône de l'application.

## Mise en ligne pour l'installer sur iPhone
1. Crée un compte GitHub si tu n'en as pas.
2. Crée un nouveau dépôt public nommé `crypto-ai-bot`.
3. Ajoute les quatre fichiers de ce dossier à la racine du dépôt.
4. Dans le dépôt, ouvre **Settings > Pages**.
5. Dans **Build and deployment**, choisis **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
6. Attends que GitHub Pages affiche l'adresse du site.
7. Sur l'iPhone, ouvre cette adresse dans Safari.
8. Appuie sur **Partager > Sur l'écran d'accueil > Ajouter**.

Le site doit être servi en HTTPS pour l'installation PWA et le service worker.

## Limites importantes
- L'analyse est déclenchée uniquement quand l'utilisateur appuie sur le bouton.
- Les signaux reposent sur une stratégie technique simple et des bougies clôturées; ce n'est pas une IA prédictive ni une garantie de performance.
- Le graphique TradingView est un widget intégré; les calculs du signal utilisent les chandeliers de l'API publique Binance.
- Les paires BTCUSDT, SOLUSDT, DOGEUSDT et PEPEUSDT sont proposées. Une paire indisponible ou non prise en charge par Binance peut échouer.
- Pas de connexion à un portefeuille et aucun ordre n'est exécuté.
- Une connexion internet est requise pour le cours, le graphique et l'analyse. Le cache hors ligne ne concerne que l'interface.
- Les règles de signal doivent être testées en historique et en paper trading avant toute utilisation réelle.
