# Weekly Meal Plan Prompt

Canonical prompt to generate a new week's plan. Open this file, update the week dates, paste into Claude, then paste the output into `meals.html`.

---

## Prompt

Generate a complete meal plan for the week of **[Sun YYYY-MM-DD] to [Sat YYYY-MM-DD]**. Output HTML that fits the `meals.html` template — I will paste it directly between the `<main>` tags.

### Recipe source

1. Read `meals/recipes.md` — the curated recipe database.
2. Pick 2 recipes: one with status **🟢 Keeper** or **⚪ Untried** (prefer Untried when options exist, so new recipes get tried). Never pick **🔴 Retire**.
3. The two picks must be **different cuisines** from each other and ideally **different from last week's** (check the git log of `meals.html` or the `meals/archive/` folder).
4. If fewer than 2 usable recipes exist, stop and ask Kangli to import more URLs before generating.

### Hard rules

1. **Meals covered**: Lunch + Dinner only (skip breakfast). 7 days × 2 = 14 meal slots total.
2. **Every meal** must include a **protein + veggie + carb**.
3. **Cook 2 times** this week:
   - Sunday (from Saturday's Walmart shop)
   - Wednesday (from Tuesday's Big Y top-up)
   - Each cook yields **7 portions** of leftovers.
4. **Leftover distribution** (fixed):
   - Recipe A covers: Sun Lunch (cook day), Sun D, Mon L, Mon D, Tue L, Tue D, Wed L = 7
   - Recipe B covers: Wed D (cook day), Thu L, Thu D, Fri L, Fri D, Sat L, Sat D = 7
5. **Cuisine rule**: Pick TWO different cuisines for Recipe A and Recipe B. NEVER Indian. Rotate week over week (don't repeat last week's cuisines).
6. **Variety**: Different protein types across the two recipes (e.g., chicken + beef, fish + tofu, pork + turkey).
7. **Walmart-first shopping**:
   - Main shop: **Saturday @ Walmart.com (zip 06226)**. Almost everything goes here.
   - Top-up shop: **Tuesday @ Big Y (zip 06226)**. Use for fresh produce that's better day-of (Recipe B's veggies), or items Walmart doesn't reliably stock at 06226.
   - Every ingredient must be confirmably at Walmart 06226 OR moved to Big Y — no ambiguous items.
8. **Recipes must be fully inline** — ingredients + steps embedded in the HTML. No external links. Clean, no ads.

### Output structure (HTML to paste between `<main>` tags)

```html
<section class="week-header">
  <h2>Week of [Month Day–Day, Year]</h2>
  <p class="schedule">
    <strong>Cook:</strong> Sun + Wed &middot; <strong>Shop:</strong> Sat @ Walmart, Tue @ Big Y
  </p>
</section>

<section>
  <h2>Meal Grid</h2>
  <table class="meal-grid">
    <thead>
      <tr><th>Day</th><th>Lunch</th><th>Dinner</th></tr>
    </thead>
    <tbody>
      <!-- 7 rows, one per day Sun→Sat. Each cell:
           <td>
             <div class="meal-name">[Recipe name]</div>
             <div class="meal-tag cook">COOK</div>  OR  <div class="meal-tag leftover">Leftover</div>
             <div class="chips">
               <span class="chip protein">[protein]</span>
               <span class="chip veg">[veg]</span>
               <span class="chip carb">[carb]</span>
             </div>
           </td>
      -->
    </tbody>
  </table>
</section>

<section>
  <h2>Recipes</h2>
  <details class="recipe-card" open>
    <summary>
      <strong>Recipe A: [Name]</strong>
      <span class="recipe-meta">[Cuisine] &middot; [Cook time] &middot; Yields 7 portions</span>
    </summary>
    <div class="recipe-body">
      <h3>Ingredients</h3>
      <ul>
        <li>[quantity] [ingredient]</li>
        ...
      </ul>
      <h3>Steps</h3>
      <ol>
        <li>[step]</li>
        ...
      </ol>
    </div>
  </details>

  <details class="recipe-card">
    <summary>...Recipe B...</summary>
    ...
  </details>
</section>

<section>
  <h2>Shopping List</h2>
  <div class="shopping-grid">
    <div class="shopping-col">
      <h3>Saturday @ Walmart (06226)</h3>
      <ul class="shopping">
        <li><span class="item">[Item + qty]</span><span class="for">[Recipe A / B / Both]</span></li>
        ...
      </ul>
    </div>
    <div class="shopping-col">
      <h3>Tuesday @ Big Y (06226)</h3>
      <ul class="shopping">
        <li>...</li>
      </ul>
    </div>
  </div>
</section>
```

### Style to keep in mind

The HTML will sit inside a page that already has CSS variables set (`--accent: #d97706`, `--fg: #1c1917`, `--bg: #fafaf9`, etc.) and classes defined: `.meal-grid`, `.meal-tag.cook`, `.meal-tag.leftover`, `.chip.protein`, `.chip.veg`, `.chip.carb`, `.recipe-card`, `.recipe-meta`, `.recipe-body`, `.shopping-grid`, `.shopping-col`, `ul.shopping`. Just use these class names — don't redefine them.

### Quality checklist before returning the HTML

- [ ] All 14 meal cells filled, every one with protein+veg+carb chips
- [ ] Sunday Lunch tagged COOK, Wednesday Dinner tagged COOK, all others tagged Leftover
- [ ] Two different cuisines, neither Indian
- [ ] Two recipes, each yielding 7 portions, scaled ingredient quantities
- [ ] Shopping list split Walmart vs Big Y, each item tagged to Recipe A / B / Both
- [ ] Full recipe steps inline, no external links
