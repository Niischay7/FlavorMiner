# Frequent Ingredient Itemsets & Random Control Cuisines

This project mines **frequent ingredient combinations** with a from-scratch **Apriori** implementation. It then builds **randomised "control" cuisines** to test which statistical patterns of real recipes come from chance and which come from culinary structure.

> Course project: Computational Gastronomy (CGAS), Assignment 2 (Group 54). It uses the 10,000-recipe dataset built in [Assignment 1](https://github.com/Niischay7/recipe-scraping-ingredient-ner).

## Highlights

| | |
|---|---|
| Transactions (recipes) | 10,000 |
| Items (unique ingredients) | 7,337 |
| Frequent itemsets (min support = 1 recipe) | **7,337** singles · **149,365** pairs · **869,641** triples |
| Correctness check | Apriori output matches a brute-force recount exactly |
| Top pair | butter + salt (13.3 % of recipes) |
| Top triple | butter + salt + sugar (5.6 %) |

## Q1: Frequent itemset mining (Apriori)

Each recipe is a *transaction* and each ingredient is an *item*. Apriori builds size-*k* candidates only from frequent size-(*k*−1) sets and prunes any candidate that has an infrequent subset. The full itemset lists are in `itemsets_size{1,2,3}.csv`, and the top 20 of each size are in `top20_itemsets_size*.csv`. The notebook also explains **support** and **confidence** and how each is used.

## Q2: Size-controlled random cuisine

Ingredients are drawn **uniformly at random**, and recipe sizes are preserved:
- **(a) Replica method:** each real recipe gets a random replica of the same size, giving 10 random cuisines. The size distribution matches exactly.
- **(b) Inverse-transform sampling:** sizes are drawn from the empirical CDF, giving 100,000 recipes whose mean size is 8.62 (the real mean is 8.61).

| Original vs replica cuisines | Original vs inverse-transform cuisine |
|---|---|
| ![](Q2a_original_vs_random_recipe_size_distribution.png) | ![](Q2b_original_vs_random_recipe_size_distribution.png) |

## Q3: Size- and frequency-controlled random cuisine

Ingredients are sampled with probability proportional to how often they occur in the real cuisine. The random cuisines reproduce the **frequency–rank curve** closely while scrambling which ingredients go together. Only about 5,700 of the 7,337 ingredients are ever drawn, so the long tail drops out.

| Recipe size: original vs random | Frequency–rank: original vs random |
|---|---|
| ![](Q3a_recipe_size_distribution_random_cuisine.png) | ![](Q3b_frequency_rank_original_vs_random.png) |

## Files

```
Q1.ipynb  Apriori frequent itemset mining, support & confidence
Q2.ipynb  size-controlled random cuisines (replica + inverse transform)
Q3.ipynb  size + frequency-controlled random cuisines
data/Q1c_recipe_ingredient_mapping.csv   input (recipe_id, ingredient_name)
itemsets_size*.csv, top20_itemsets_size*.csv, *.png   outputs
```

**Tech:** Python · pandas · NumPy · matplotlib · Jupyter
