# Christmas-Retail-Analysis
Comprehensive review of holiday revenue, campaign profitability, fulfillment delays, return costs, and disposal exposure across Web, Stores, and Marketplaces (Black Friday through New Year).

![](https://github.com/Jadonsofficiall/Christmas-Retail-Analysis/blob/main/Screenshot%202026-12-29%20002439.png)

# 1. Executive Summary
During the festive season, retail operations generated $44.84M in total revenue across 45,000 orders (328,000 units sold across 182,140 order lines), delivering $11.30M in gross profit (a 25.2% gross margin). While peak-season campaigns successfully drove top-line volume—with Holiday and Black Friday contributing 80.4% of summed campaign profit—three operational pressures created substantial
margin and customer-experience exposure:

* Systemic late deliveries (69.0% delayed): On-time delivery rate stood at just 31.0% (displayed as
0.31), with nearly uniform ~2-day delays across every carrier (1.948–1.974 days late) and every
warehouse (1.94–1.98 days late).
* High cost of returns ($4.00M): Across 22K returns (21,709 exact rows in the Returns table), returned item costs equaled 8.9% of revenue and 35.4% of gross profit. Three preventable causes—Wrong Size, Changed Mind, and Defective—accounted for 75.0% ($3.00M) of total return cost.
* Write-off disposal exposure ($3.60M): While $2.40M (60.0%) of returned-item cost routed to Resell, $1.60M (40.0%) routed to Write-off alongside a $3.60M Disposal Total Loss Row bar (2.25× write-off item cost), pending a Power BI model audit.
  
## Headline Opportunity:
Targeted interventions across sizing/fit prevention (20% cut), fulfillment cutoffs (50% cut to late-delivery returns), and pre-shipment quality assurance (25% cut to defective returns) yield an illustrative $945,500 in return-cost reduction—equal to 23.6% of total return costs or 8.4% of reported gross profit.

# 2. Core Financial & Operational Snapshot
Table 1 consolidates top-line KPIs reported on Pages 1 and 2 of the Power BI dashboard alongside key derived unit economics and ratios. Note that after deducting reported shipping costs ($500,100) from gross profit ($11.30M), $10.80M (24.1% margin) remains prior to confirming whether return and disposal costs are already embedded inside Total Cost ($33.54M).

![](https://github.com/Jadonsofficiall/Christmas-Retail-Analysis/blob/main/Screenshot%202026-12-29%20002018.png)

## Product Category Margin Uniformity:
Across all 10 product categories (covering 4,000 SKUs in the Product table), gross profit margins cluster tightly within a 2.0 percentage-point band (24%–26%). Beauty and Grocery lead at 26.0%, Apparel trails at 24.0% (creating compounded margin pressure
alongside Wrong Size returns), and Books, Electronics, Footwear, Home, Jewelry, Sports, and Toys all sit flat at 25.0%.

## Top 10 Promotions Efficiency Signal:
On Page 2's Top 10 Promotions by Budget & Profit chart (which uses two green tones without a y-axis scale or data labels), planned budget bar heights span 14.0× from the smallest promotion (PR029) to the largest (PR003), while promotion profit bars remain nearly flat (only a 1.19× span between PR041 and PR059). Lower-budget promotions (PR029, PR007, PR046) show profit bars exceeding budget, whereas higher-budget promotions (PR025, PR015, PR030, PR041, PR021, PR059, PR003) show profit bars below budget—signaling diminishing returns to scale pending dollar-scale verification.

# 4. Fulfillment & Delivery Performance
Only 31.0% of the 45,000 shipments arrived on or before their promised date, leaving 69.0% delayed.
Comparing performance across all four carriers and all five warehouses reveals virtually no operational
spread:

![](https://github.com/Jadonsofficiall/Christmas-Retail-Analysis/blob/main/Screenshot%202026-12-29%20002945.png)

## Key Operational Insight:
Because every carrier and every warehouse misses delivery promises by roughly two full days, late deliveries reflect a systemic upstream bottleneck—such as peak order-topack processing delays, aggressive checkout promise dates, or dispatch cutoffs—rather than an underperforming vendor or facility. Simply switching carriers will not resolve the 69.0% late-shipment rate.

# 5. Returns & Disposal Write-Off Exposure
Total returned-item cost reconciles cleanly at $4.00M across both Page 2 visuals: the five reason-code bars sum to $4.00M, and the two disposition bars (Sum of Returned Item Cost) split into $2.40M Resell (60.0%) and $1.60M Write-off (40.0%).

![](https://github.com/Jadonsofficiall/Christmas-Retail-Analysis/blob/main/Screenshot%202026-12-29%20003104.png)
![](https://github.com/Jadonsofficiall/Christmas-Retail-Analysis/blob/main/Screenshot%202026-12-29%20003127.png)

## Disposal Loss Stack:
The Write-off bar displays $3.60M in Sum of Disposal Total Loss Row stacked
beneath $1.60M in returned item cost ($5.20M combined bar height). Stakeholders must not add
$4.00M and $3.60M into a $7.60M net loss until the Power BI relationship audit confirms whether $3.60M
captures incremental liquidation/handling costs or reflects row duplication.

# 6. Prioritized Action Plan & Recommendations
1. Reduce Wrong Size & Changed Mind Returns ($438,000–$657,000 illustrative upside): Deploy interactive sizing guides, detailed fit imagery, and exchange-first gift return portals—starting with Apparel (which also carries the lowest reported margin at 24.0%). A 20.0% to 30.0% reduction across this $2.19M pool (54.8% of total return cost) recovers $438,000 to $657,000.
2. Fix Shared Fulfillment Cutoffs & SLA Promises ($305,000 illustrative upside): Audit upstream pick/pack capacity, warehouse dispatch cutoffs, and checkout delivery-date promises before next peak season rather than renegotiating individual carriers. Halving Late Delivery return costs ($610,000) frees $305,000 while repairing the 69.0% delayed-delivery experience.
3. Tighten Pre-Shipment QA & Reallocate High-Budget Promotions ($202,500 Defective upside): Inspect high-defect SKUs and vendors prior to holiday dispatch to trim the $810,000 Defective pool by 25.0%. Before renewing next year's promotional calendar, verify exact dollar ROI for PR003, PR059, and PR021 and shift marginal spend toward smaller, higher-ratio mechanics modeled on PR029, PR007, and PR046.

![](https://github.com/Jadonsofficiall/Christmas-Retail-Analysis/blob/main/Screenshot%202026-12-29%20002540.png)
