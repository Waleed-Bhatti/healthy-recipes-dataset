# Healthy Recipes Dataset

A small open dataset of healthy, everyday recipes with ingredients, timings and nutrition info, published by [HealthyBite Recipes](https://www.healthybiterecipes.com/).

Useful for meal-planner apps, nutrition tools, recipe-schema demos, student projects and blog tooling.

## What's inside

| File | Description |
|---|---|
| `recipes.json` | 6 recipes with full detail: ingredients, prep/cook/total time, servings, nutrition per serving, labels and source URL |
| `recipes.csv` | Same 6 recipes in flat CSV format (opens in Excel / Google Sheets) |
| `recipe-index.csv` | Index of all 59 recipes published Sep-Dec 2026: title, month and URL |

The dataset grows as new recipes are published.

## Fields (`recipes.json`)

| Field | Meaning |
|---|---|
| `title` | Recipe title |
| `category` | Main category (Breakfast, Dinner, Drink, Side Dish) |
| `labels` | Blog labels / tags |
| `published` | Publish date (YYYY-MM-DD) |
| `prep_time_min`, `cook_time_min`, `total_time_min` | Times in minutes |
| `extra_time_note` | Extra waiting time not counted in the total (e.g. overnight chill) |
| `servings` | Number of servings |
| `ingredients` | List of ingredients with quantities |
| `nutrition_per_serving` | Calories (kcal), protein, carbs, fat, fiber and sugar in grams. `null` means not published |
| `dietary_tags` | Diet tags such as vegan, high protein, make-ahead |
| `url` | Full recipe page |

## Example

```python
import json

with open("recipes.json") as f:
    recipes = json.load(f)

high_protein = [r for r in recipes if r["nutrition_per_serving"]["protein_g"] >= 20]
for r in high_protein:
    print(r["title"], r["nutrition_per_serving"]["protein_g"], "g protein")
```

## Notes

- Nutrition values are **estimates** per serving, based on the recipe as written (without optional toppings or sides). They are not medical or dietetic advice.
- Each recipe's full method, photos, substitutions and storage tips are on the source page linked in `url`.

## License

Data is free to use in apps, research and blogs under the MIT License. Please credit the source.

## Source

Created by [HealthyBite Recipes](https://www.healthybiterecipes.com/) - simple, wholesome everyday cooking: high-protein dinners, 30-minute meal prep ideas, quick breakfasts and no refined sugar desserts.
