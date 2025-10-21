# pricing-call-black-scholes-montecarlo
Projet de Master 2 — Étude et implémentation du modèle de Black–Scholes et de la méthode de Monte Carlo pour le pricing d’un call européen. Inclut une présentation théorique détaillée, la dérivation des Greeks, la comparaison numérique des deux approches et un rapport complet en LaTeX.

Projet réalisé par **Abir Bennis**  
_Master MMMEEF — Université Paris 1 Panthéon–Sorbonne_  
📅 Octobre 2025  

---

## 🎯 Objectif du projet

Ce projet présente une **étude complète de la valorisation d’un call européen**, à travers deux approches fondamentales de la finance quantitative :

1. **Le modèle analytique de Black–Scholes**, qui fournit une formule fermée pour le prix et les sensibilités (*Greeks*).  
2. **La méthode numérique de Monte Carlo**, utilisée pour estimer la valeur du call par simulation stochastique.

L’objectif est de comparer la précision, la stabilité et les avantages de ces deux méthodes, tout en illustrant les liens entre approche théorique et approche computationnelle.

---

## 🧩 Méthodologie

### 1. Modèle de Black–Scholes
- Dérivation de la formule fermée à partir du mouvement brownien géométrique.  
- Calcul des sensibilités (*Delta, Gamma, Vega, Theta, Rho*) à l’aide des dérivées partielles du prix.  
- Discussion des hypothèses (marché frictionless, taux constant, volatilité constante, etc.).  

### 2. Simulation de Monte Carlo
- Génération d’un grand nombre de trajectoires simulées du prix de l’actif sous la mesure risque-neutre.  
- Estimation du prix du call par moyenne des payoffs actualisés.  
- Calcul de l’erreur-type et analyse de la convergence statistique.  

### 3. Comparaison numérique
- Vérification de la cohérence entre la valeur analytique et la valeur simulée.  
- Étude de l’impact du nombre de simulations sur la précision du résultat.  
- Discussion sur les avantages et limites pratiques des deux approches.

---

---

## 📊 Résultats principaux

- Le prix obtenu par **Monte Carlo** converge vers la valeur analytique donnée par **Black–Scholes** lorsque le nombre de simulations devient grand.  
- L’erreur-type décroît selon une loi en $1/\sqrt{n}$, confirmant la théorie statistique.  
- Les *Greeks* calculés analytiquement permettent de mesurer la sensibilité du call aux variations de paramètres clés (prix du sous-jacent, volatilité, taux, etc.).  
- La méthode de Monte Carlo, bien que plus coûteuse en calcul, reste une approche universelle applicable à des produits dérivés plus complexes.

---

## 🧠 Enseignements tirés

Ce projet m’a permis de :
- Relier la **théorie mathématique de la finance** à la **programmation numérique** ;  
- Manipuler des outils concrets (Python, NumPy, LaTeX) pour la simulation et la mise en forme du rapport ;  
- Approfondir la compréhension du lien entre les modèles analytiques et leurs approximations stochastiques.

---



