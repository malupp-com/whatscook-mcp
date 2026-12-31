---
name: plan-the-week
description: Plan several days of meals from the recipes saved in WhatsCook and put the ingredients on the shopping list. Use when someone asks for a meal plan, dinner ideas from their own recipes, or a grocery list for planned meals.
---

# Plan the week with WhatsCook

1. Read the current plan with `get_meal_plan` for the requested dates, so existing meals stay in place.
2. Find candidates with `search_recipes`. Use `ingredients` for things to use up and `lastCookedBefore` to avoid recent meals.
3. Ask about servings and days to skip if the request does not say.
4. Suggest the meals. Use `preview_week` to show the effect on the shopping list without saving.
5. Save with one `save_meal_plan` call once the person agrees.
6. Report what the tool returned. If the change is pending, say so: it is not saved until the person confirms it.
