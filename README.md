# AdNabu QA Engineer Assignment

Selenium automation for the AdNabu Shopify test store.  
**TC-A01:** Search for "snowboard" → open first result → add to cart → verify cart count.

---

## Repository Structure

```
adnabu-qa/
├── test_adnabu_store.ipynb    ← Jupyter notebook (all cells + outputs)
├── requirements.txt           ← Python dependencies
├── .gitignore                 ← ignore cache/checkpoints
├── README.md                  ← this file
├── AdNabu_TestCases.xlsx      ← 6 test cases in required format
```

---

## Store Details

| Field | Value |
|---|---|
| URL | https://adnabu-store-assignment1.myshopify.com |
| Password | `AdNabuQA` |
| Theme | Shopify Dawn |
| Search keyword | `snowboard` |
| Expected product | The Complete Snowboard — $699.95 |
| Colour variants | Ice · Dawn · Powder · Electric · Sunset (all in stock) |

---

## Setup & Run

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/adnabu-qa.git
cd adnabu-qa
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter Notebook
```bash
jupyter notebook
```
Browser opens at **http://localhost:8888**

### 4. Open the notebook
Click `test_adnabu_store.ipynb` in the Jupyter file browser

### 5. Run all cells
**Kernel → Restart & Run All**  
or run each cell one by one with `Shift + Enter`

---

## Notebook Cells

| Cell | What it does |
|---|---|
| Cell 1 | Install dependencies |
| Cell 2 | Import Selenium libraries |
| Cell 3 | Configuration & CSS selectors |
| Cell 4 | Launch Chrome & unlock store password |
| Cell 5 | Search for "snowboard" — verify 13 results |
| Cell 6 | Click first product (The Complete Snowboard) |
| Cell 7 | Select colour variant & click Add to cart |
| Cell 8 | Verify cart count badge shows 1 |
| Cell 9 | Close browser |

---

## Verified CSS Selectors

All selectors live-inspected on the store using browser DevTools (May 2026).

| Element | CSS Selector | Notes |
|---|---|---|
| Password input | `#password` | `input[name="password"]` |
| Search icon | `summary.header__icon--search` | Dawn theme `<summary>` — NOT a `<button>` |
| Search input | `#Search-In-Modal` | `name="q"`, `type="search"` |
| Result count | `p[role='status']:not([class])` | 3 elements match; only this one is visible |
| Product link | `main li.grid__item h3.card__heading a` | JS click — each card rendered twice in DOM |
| Variant radio | `.product-form__input input[type='radio']` | Colour swatches |
| Add to cart | `button[name='add'].product-form__submit` | Disabled + "Sold out" when OOS |
| Cart count | `.cart-count-bubble span[aria-hidden='true']` | Only in DOM when cart is non-empty |

---

## Bugs Fixed During Debugging

| Cell | Error | Root Cause | Fix |
|---|---|---|---|
| Cell 5 | `NoSuchElementException` | `p.subtitle` does not exist on page | Use `p[role='status']:not([class])` |
| Cell 5 | `TimeoutException` | Hidden `p[role=status]` matched first | Use `find_element` instead of `wait.until(visibility)` |
| Cell 6 | `ElementNotInteractableException` | Shopify renders each card twice — first is 0×0 hidden duplicate | Use `execute_script` with `getBoundingClientRect().width > 0` |
| Driver | `OSError WinError 193` | `webdriver-manager` wrong binary for Python 3.14 | Removed `webdriver-manager` — Selenium 4.6+ manages driver automatically |

---

## Test Cases

| TC ID | Description | Type | Expected Result |
|---|---|---|---|
| TC-S01 | Search "shirt" → valid results | Positive | 7 results found for "shirt" |
| TC-S02 | Search "xyznonexistent999" → no results | Negative | No results message shown |
| TC-S03 | Empty search → blank page | Edge Case | No crash, blank search page |
| TC-C01 | Add in-stock snowboard to cart | Positive | Cart badge shows 1 |
| TC-C02 | Sold-out product — button disabled | Negative | Button greyed, cart unchanged |
| TC-C03 | Add same product twice | Edge Case | Cart count = 2, subtotal doubles |
