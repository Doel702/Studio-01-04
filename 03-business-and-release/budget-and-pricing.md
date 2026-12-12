# Estimated Budget and Pricing Math

All amounts are **USD estimates** for a small team building the scoped PC version of THE HUNTING GROUND. Rates and vendor costs are planning assumptions, not quotes. Labor hours match the 3,500-hour schedule.

## Budget

| Cost row | Estimate | Calculation / note |
|---|---:|---|
| Game designer | $9,000 | 300h × $30/h |
| Programmer | $58,500 | 1,300h × $45/h |
| 3D artist/animator | $23,100 | 660h × $35/h |
| Sound designer | $7,040 | 220h × $32/h |
| QA tester | $7,040 | 320h × $22/h |
| Marketing manager | $4,200 | 150h × $28/h |
| Player support specialist | $2,200 | 100h × $22/h |
| Producer/project manager | $14,400 | 450h × $32/h |
| **Labor subtotal** | **$125,480** | 3,500 hours |
| Art assets, fonts, and licensed materials | $2,000 | Estimate; additional to artist labor |
| Music and sound-library licenses | $1,200 | Estimate; additional to sound-designer labor |
| Software, build services, and cloud hosting | $3,600 | Estimate for seven months |
| Test devices and external playtesting | $3,000 | Estimate |
| Store/release administration and ratings preparation | $1,500 | Estimate; no account opened or fee paid |
| Advertising and launch promotion | $4,000 | Estimate for planned paid/organic campaign; video generation excluded |
| Accessibility and localization | $2,500 | Estimate for captions, review, and initial language work |
| Legal, privacy, and bookkeeping review | $1,200 | Estimate |
| **Non-labor subtotal** | **$19,000** | 8 non-labor cost rows |
| **Subtotal before backup** | **$144,480** | $125,480 + $19,000 |
| **Backup reserve** | **$14,448** | 10% × $144,480 |
| **Estimated total project cost** | **$158,928** | $144,480 + $14,448 |

### Math check

Labor: $9,000 + $58,500 + $23,100 + $7,040 + $7,040 + $4,200 + $2,200 + $14,400 = **$125,480**.

Total: $125,480 labor + $19,000 non-labor + $14,448 reserve = **$158,928**.

## First funding milestone

The recommended first commitment is a **four-week, five-person prototype test** with a **$13,156 estimated cap**. This amount is included in the $158,928 full-plan estimate, not added to it.

| Prototype role/cost | Estimate | Calculation |
|---|---:|---|
| Game designer | $1,200 | 40h × $30/h |
| Programmer | $7,200 | 160h × $45/h |
| 3D artist/animator | $700 | 20h × $35/h |
| Sound designer | $640 | 20h × $32/h |
| QA tester | $880 | 40h × $22/h |
| Producer/project manager | $640 | 20h × $32/h |
| **Prototype labor** | **$11,260** | 300 hours |
| Prototype test/build services | $700 | Allocated from the software/testing lines above |
| Prototype subtotal | $11,960 | |
| Prototype reserve | $1,196 | 10% × $11,960; allocated from the full-plan reserve |
| **Prototype cap** | **$13,156** | Included in the full-plan total |

The 300 prototype hours are a subset of the scheduled 3,500 hours. This milestone uses one graybox map, one generator objective, a basic Fear meter, and a small set of real/fake sounds. It tests one match with one hunter and four survivors. Funding for the rest of production should wait until the studio reviews the pre-agreed test signals in team-schedule-and-risks.md and decides whether the core loop merits the next milestone.

## Store and fee assumption

Selected store: **Epic Games Store**. The user's requested planning assumption is a flat **12% store share** on every sale. This keeps the classroom math simple and is conservative for a small title: Epic's current published terms give developers 100% of the first $1 million in annual net revenue per product, then use the standard 88/12 share above that threshold. The model below still uses 12% from the first sale, per the chosen assumption. See [Epic's revenue-share terms](https://store.epicgames.com/distribution/revenue-programs/revenue-share/).

## Two price choices

The selected price is **$19.99 one-time**. The lower-price alternative is **$14.99 one-time**. One-time pricing fits the concept better than selling cosmetics before the core game is proven: players know the full price up front and the plan does not depend on repeated spending.

| Choice | List price | Assumed 12% store share | Studio keeps per copy before tax/refunds |
|---|---:|---:|---:|
| **Selected: one-time purchase** | $19.99 | $2.40 | **$17.59** |
| Alternative: one-time purchase | $14.99 | $1.80 | **$13.19** |

## Copies needed to cover the estimated project cost

This is a simple break-even estimate: total project cost ÷ money retained per copy, rounded up to a whole sale.

| Scenario | Price | Fee assumption | Studio keeps per copy | Copies to cover $158,928 |
|---|---:|---:|---:|---:|
| Base case — selected price/store assumption | $19.99 | 12% | $17.59 | **9,035** |
| Lower-price comparison, same fee | $14.99 | 12% | $13.19 | **12,049** |
| Worse case — discounted price and higher fee stress test | $14.99 | 30% | $10.49 | **15,147** |

The break-even counts use the exact unrounded per-sale amounts ($17.5912, $13.1912, and $10.493) before rounding the copy count up; the table rounds per-sale amounts to cents for readability. The 30% line is a stress-test assumption, **not** the selected Epic fee. It illustrates how a lower realized price and a larger platform cut increase the number of buyers needed. Each result excludes taxes, refunds, regional pricing, sale discounts beyond the lower-price case, payment-processing adjustments, and any publisher share. Real take-home would vary. These are copies needed to recover the estimated project budget, not a sales forecast or a promise of profit.

## What the numbers mean

At $19.99 and the flat 12% assumption, each copy contributes about $17.59 toward costs. The team would need roughly 9,035 copies to recover the estimated $158,928. At $14.99, the per-copy amount falls to about $13.19, so the break-even count rises to 12,049. The worse-case example rises to 15,147. This makes the selected $19.99 price easier to support financially, but it still depends on proving that players value the fear-and-sound concept.