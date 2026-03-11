
Dans ce projet j'ai extrait et visualisé des données boursières de Tesla (TSLA) et GameStop (GME) en combinant deux méthodes
l'API financière yfinance et le webscraping avec BeautifulSoup.
Ce que j'ai fait
1. Extraction des données boursières avec yfinance

Utilisé la bibliothèque yfinance pour récupérer l'historique complet des prix des actions Tesla et GameStop via la fonction history(period="max").

2. Extraction des revenus par webscraping

Téléchargé des pages web avec la bibliothèque requests
Parsé le HTML avec BeautifulSoup
Extrait les tableaux de revenus trimestriels de Tesla et GameStop avec read_html
Nettoyé les données en supprimant les symboles $, les virgules et les valeurs nulles

3. Visualisation des données

Créé des graphiques avec Matplotlib affichant sur deux axes :

L'évolution du prix de l'action (jusqu'à juin 2021)
L'évolution du chiffre d'affaires trimestriel



Technologies utilisées

yfinance, pandas, requests, BeautifulSoup, matplotlib

Compétences acquises

Collecte de données financières via API
Webscraping et nettoyage de données
Visualisation de données avec Python
