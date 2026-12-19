# TD05 — Corrigé détaillé

Ce document rassemble les réponses des exercices du TD05 (Matplotlib, dictionnaires et Pandas). Les cellules de préparation des données du notebook d'énoncé doivent être exécutées avant les exercices qui les utilisent.

## 1. Matplotlib

### 1.1 Tracés de base

**1. Tracé linéaire — population mondiale (1950–2100)**

```python
print(year[-1])
print(pop[-1])

import matplotlib.pyplot as plt
plt.plot(year, pop)
plt.show()
```

Résultat attendu pour la dernière année : **2100** ; population projetée : **10.85 milliards**.

**2. Tracé linéaire — PIB et espérance de vie**

```python
print(gdp_cap[-1])
print(life_exp[-1])

plt.plot(gdp_cap, life_exp)
plt.show()
```

**3. Nuage de points — PIB et espérance de vie**

```python
plt.scatter(gdp_cap, life_exp)
plt.xscale('log')
plt.show()
```

L'échelle logarithmique rend mieux visible la relation positive entre PIB par habitant et espérance de vie.

**4. Nuage de points — population et espérance de vie**

```python
import matplotlib.pyplot as plt
plt.scatter(pop, life_exp)
plt.show()
```

Il n'apparaît pas de relation simple et nette : la population seule n'explique pas l'espérance de vie.

### 1.2 Histogrammes

**5. Histogramme de l'espérance de vie en 2007**

```python
plt.hist(life_exp)
plt.show()
```

**6. Comparaison de 5 et 20 classes**

```python
counts, edges, _ = plt.hist(life_exp, bins=5)
plt.show()
plt.clf()

print("Classe la plus représentée :", int(counts.argmax()) + 1)

plt.hist(life_exp, bins=20)
plt.show()
plt.close()
```

Avec 5 classes, la classe la plus représentée est celle dont l'indice est donné par `counts.argmax() + 1`. Avec 20 classes, on obtient davantage de détails, mais la distribution peut être moins facile à lire d'un seul coup d'œil.

**7. Comparaison des distributions 1950 et 2007**

```python
plt.hist(life_exp, bins=15)
plt.show()
plt.clf()

plt.hist(life_exp1950, bins=15)
plt.show()
plt.clf()
```

La différence est importante : l'espérance de vie est globalement plus élevée en 2007 qu'en 1950.

**8. Choisir la bonne visualisation — distribution des notes**

Réponse : **3 — histogramme**. Il permet de visualiser la distribution d'une seule variable numérique.

**9. Choisir la bonne visualisation — longueur des réponses et notes**

Réponse : **2 — nuage de points**. Il permet d'étudier la relation entre deux variables numériques.

### 1.3 Personnalisation des graphiques

**10. Ajouter les étiquettes et le titre**

```python
plt.scatter(gdp_cap, life_exp)
plt.xscale('log')

xlab = 'GDP per Capita [in USD]'
ylab = 'Life Expectancy [in years]'
title = 'World Development in 2007'

plt.xlabel(xlab)
plt.ylabel(ylab)
plt.title(title)
plt.show()
```

**11. Personnaliser les graduations de l'axe x**

```python
plt.scatter(gdp_cap, life_exp)
plt.xscale('log')
plt.xlabel('GDP per Capita [in USD]')
plt.ylabel('Life Expectancy [in years]')
plt.title('World Development in 2007')

tick_val = [1000, 10000, 100000]
tick_lab = ['1k', '10k', '100k']
plt.xticks(tick_val, tick_lab)
plt.show()
```

**12. Adapter la taille des bulles à la population**

```python
import numpy as np

np_pop = np.array(pop)
np_pop = np_pop * 2

plt.scatter(gdp_cap, life_exp, s=np_pop)
plt.xscale('log')
plt.xlabel('GDP per Capita [in USD]')
plt.ylabel('Life Expectancy [in years]')
plt.title('World Development in 2007')
plt.xticks([1000, 10000, 100000], ['1k', '10k', '100k'])
plt.show()
```

**13. Colorer les bulles selon le continent**

```python
plt.scatter(
    x=gdp_cap,
    y=life_exp,
    s=np.array(pop) * 2,
    c=col,
    alpha=0.8
)
plt.xscale('log')
plt.xlabel('GDP per Capita [in USD]')
plt.ylabel('Life Expectancy [in years]')
plt.title('World Development in 2007')
plt.xticks([1000, 10000, 100000], ['1k', '10k', '100k'])
plt.show()
```

**14. Ajouter des annotations et une grille**

```python
plt.scatter(
    x=gdp_cap,
    y=life_exp,
    s=np.array(pop) * 2,
    c=col,
    alpha=0.8
)
plt.xscale('log')
plt.xlabel('GDP per Capita [in USD]')
plt.ylabel('Life Expectancy [in years]')
plt.title('World Development in 2007')
plt.xticks([1000, 10000, 100000], ['1k', '10k', '100k'])

plt.text(1550, 71, 'India')
plt.text(5700, 80, 'China')
plt.grid(True)
plt.show()
```

## 2. Dictionnaires et Pandas

### 2.1 Dictionnaires

**15. Retrouver la capitale de l'Allemagne à partir de deux listes**

```python
countries = ['spain', 'france', 'germany', 'norway']
capitals = ['madrid', 'paris', 'berlin', 'oslo']

ind_ger = countries.index('germany')
print(capitals[ind_ger])
```

Résultat : `berlin`.

**16. Construire le dictionnaire Europe**

```python
europe = {
    'spain': 'madrid',
    'france': 'paris',
    'germany': 'berlin',
    'norway': 'oslo'
}
print(europe)
```

**17. Accéder aux clés et à une valeur**

```python
print(europe.keys())
print(europe['norway'])
```

**18. Ajouter des pays**

```python
europe['italy'] = 'rome'
print('italy' in europe)

europe['poland'] = 'warsaw'
print(europe)
```

**19. Corriger le dictionnaire**

```python
europe['germany'] = 'berlin'
del europe['australia']
print(europe)
```

**20. Dictionnaire imbriqué**

```python
europe = {
    'spain': {'capital': 'madrid', 'population': 46.77},
    'france': {'capital': 'paris', 'population': 66.03},
    'germany': {'capital': 'berlin', 'population': 80.62},
    'norway': {'capital': 'oslo', 'population': 5.084}
}

print(europe['france']['capital'])

data = {'capital': 'rome', 'population': 59.83}
europe['italy'] = data
print(europe)
```

### 2.2 Pandas et DataFrames

**21. Construire un DataFrame depuis un dictionnaire**

```python
import pandas as pd

names = ['United States', 'Australia', 'Japan', 'India',
         'Russia', 'Morocco', 'Egypt']
dr = [True, False, False, False, True, True, True]
cpc = [809, 731, 588, 18, 200, 70, 45]

my_dict = {
    'country': names,
    'drives_right': dr,
    'cars_per_cap': cpc
}
cars = pd.DataFrame(my_dict)
print(cars)
```

**22. Définir les étiquettes des lignes**

```python
row_labels = ['US', 'AUS', 'JPN', 'IN', 'RU', 'MOR', 'EG']
cars.index = row_labels
print(cars)
```

**23. Importer le fichier CSV**

```python
import pandas as pd

cars = pd.read_csv('cars.csv')
print(cars)
```

**24. Utiliser la première colonne comme index**

```python
cars = pd.read_csv('cars.csv', index_col=0)
print(cars)
```

**25. Sélectionner des colonnes avec les crochets**

```python
print(cars['country'])  # Series
print(cars[['country']])  # DataFrame
print(cars[['country', 'drives_right']])
```

**26. Sélectionner des lignes avec une tranche**

```python
print(cars[0:3])  # 3 premières observations
print(cars[3:6])  # observations d'indices 3, 4 et 5
```

**27. Sélectionner des lignes avec loc et iloc**

```python
print(cars.iloc[2])             # Japon : Series
print(cars.loc[['AUS', 'EG']])  # Australie et Égypte : DataFrame
```

**28. Sélectionner simultanément lignes et colonnes**

```python
print(cars.loc['MOR', 'drives_right'])
print(cars.loc[['RU', 'MOR'], ['country', 'drives_right']])
```

**29. Sélectionner des colonnes avec loc**

```python
print(cars.loc[:, 'drives_right'])  # Series
print(cars.loc[:, ['drives_right']])  # DataFrame
print(cars.loc[:, ['cars_per_cap', 'drives_right']])
```

---

## Vérifications et remarques

- Les exercices de code présents dans `td05_enonce.ipynb` contiennent déjà des réponses. Ce corrigé les rassemble dans un ordre lisible et ajoute les explications attendues.
- Pour les histogrammes, le nombre exact de pays par classe dépend des bornes calculées par Matplotlib ; le code affiche les effectifs et identifie la classe la plus remplie.
- Le fichier `cars.csv` doit être présent dans le répertoire d'exécution du notebook avant les exercices Pandas qui le chargent.
- Les graphiques doivent être exécutés dans l'ordre après les cellules qui définissent leurs listes de données.
