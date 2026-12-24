# LifeGrid-360
LIFEGRID 360 is a tool that shows whether a family's money and life insurance are enough if their income is suddenly disrupted.  A family adds its expenses, loans, savings and insurance, and it shows how many months the savings will last and how big any shortfall or protection gap is.  
# LIFEGRID 360 Shock Simulator
Live demo : https://pragnyamehar-create.github.io/LifeGrid-360/

A browser prototype that shows how long a family's savings last if income pauses, and the protection gap if the primary earner is lost.

## Features

- **Runway:** months your savings can cover
- **Money calendar:** the first month the family falls short
- **Try a fix:** trim living costs or add emergency savings (affects the income-pause scenario only)
- **Protection gap:** future needs compared with savings plus life cover
- **Restore sample:** reset to the made-up sample household

## Run it

1. Download `index.html`.
2. Open it in a web browser.

It is one file with HTML, CSS and plain JavaScript. There is nothing to install.

## How to use

1. Enter your household figures.
2. Move the slider to set how long income pauses.
3. Add any other monthly income.
4. Try a fix and watch the calendar change.

## Calculations

- `incomePause()`: monthly outflow = living costs + EMI + education fees − other income. Runway = savings ÷ outflow.
- `earnerLoss()`: gap = (loan + education fund + living costs × 12 × years) − (savings + life cover).

Negative results are shown as zero.

With the sample data: **8 months** of runway, a **₹3 lakh** shortfall over 12 months, and a **₹33 lakh** protection gap.

## Limitations

This is an estimate, not financial advice. It ignores inflation, investment returns, taxes and other insurance. Life cover depends on policy terms. It has no document upload, AI or advisor features yet.

## Team

SBI_SMASHERS. Built for an SBI Life-focused ideathon; not an official SBI Life product.
