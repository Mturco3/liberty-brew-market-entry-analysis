# Liberty Brew Market Entry Analysis
**Data-Driven Innovation Project - Montgomery County, MD**

## Introduction

This project was developed by Group 9 (Michele Turco, Matilde Marucci, Mattia Cervelli, Amanda Ambrosone, Eliya Allam, Chiara Valentini, Ludovica Congedo) as part of the Data Driven Innovation course at Luiss University for the academic year 2025-2026, in collaboration with Accenture.

The analysis examines the feasibility and strategic approach for Liberty Brew, a premium American craft brewery established in Ohio two years ago, to expand into the Montgomery County, Maryland market. Liberty Brew positions itself as higher-than-average in quality but faces the challenge of limited initial production capacity and the need to maintain premium pricing in a new market. The analysis draws on official alcohol sales data from Montgomery County Alcohol Beverage Services covering 296,872 transactions from 2017 to 2020.

## Goal

Liberty Brew seeks to enter Montgomery County with a data-driven market entry strategy that balances premium positioning with practical production constraints. The project aims to analyze the competitive landscape of Montgomery County's beer market, identify strategic opportunities for a premium craft brewery in a controlled distribution environment, and develop a comprehensive action plan encompassing product positioning, pricing, distribution channels, and promotional timing. The central challenge is establishing a foothold in a mature market dominated by imported premium lagers and large domestic brewers while maintaining differentiation through quality and innovation.

## Repository Structure

```
.
├── analysis.ipynb                    # Main Jupyter notebook with data analysis
├── report/
│   ├── Report.tex                   # LaTeX source for written report
│   └── Report.pdf                   # Final report (21 pages)
├── README.md                         # This file
└── .gitignore                        # Git ignore rules

Excluded from version control:
├── data/                            # Original datasets (296,872 records)
├── Images/                          # Generated visualizations (19 PNG files)
├── Introducing Liberty Brew.pdf     # Presentation deck (124 MB - too large for GitHub)
└── .venv/                           # Python virtual environment
```

Note: The presentation file "Introducing Liberty Brew.pdf" exceeds GitHub's 100 MB file size limit and is available separately upon request.

## Methodology

The analysis is implemented in a Jupyter notebook (analysis.ipynb) using Python with pandas, matplotlib, seaborn, and numpy libraries. The workflow begins with loading the official Montgomery County ABS dataset covering June 2017 through September 2020, though with discontinuous monthly coverage. The dataset contains 296,872 observations across 10 variables including year, month, supplier, item code, item description, item type, retail sales, retail transfers, warehouse sales, and a derived period column.

Data preprocessing involves filtering out non-commercial categories such as dunnage, reference items, and store supplies to focus exclusively on beer, wine, and liquor products. A separate dataframe isolates beer-specific transactions for competitive analysis. The analysis then proceeds through six major components: market structure assessment examining the distribution of sales across retail and warehouse channels, product mix analysis comparing beer, wine, and liquor categories, temporal analysis identifying seasonal patterns, demographic profiling of Montgomery County residents, competitive landscape evaluation ranking suppliers and products by sales volume, and strategic opportunity identification through gap analysis.

All visualizations are generated programmatically and saved as 300 DPI PNG files in the Images directory using matplotlib's savefig function with bbox_inches='tight' to ensure consistent presentation quality. The code creates the Images directory automatically if it does not exist, ensuring reproducibility. Key analytical techniques include correlation analysis between sales channels, time series decomposition for seasonality detection, aggregation by supplier and product to identify market leaders, and format analysis distinguishing between on-premise (single bottles) and off-premise (multipacks) consumption patterns.

## AS IS Assessment

### Dataset Overview

The foundation of this analysis rests on the Montgomery County Alcohol Beverage Services dataset, published on the Montgomery County Open Data Portal and containing detailed records of every legal alcohol transaction in the county. The dataset spans 296,872 observations and ten variables, providing granular visibility into product movement across 31,332 unique item codes distributed by 390 suppliers. The temporal coverage extends from June 2017 through September 2020, though not continuously, with complete coverage for portions of 2017, 2019, and 2020, while 2018 contains only January and February data. Despite these gaps, the available periods provide sufficient data to characterize market structure, competitive dynamics, and seasonal patterns.

Each record captures the year and month, supplier name, item code and description, item type classification, and three volume measures: retail sales, retail transfers, and warehouse sales. This structure enables reconstruction of product-level performance, supplier presence, and channel distribution across the county's controlled alcohol market. Missing data is minimal, affecting fewer than ten supplier entries and one item type entry out of nearly 300,000 records, and does not materially compromise the analysis. The breadth of attributes and the granularity of sales measures make this dataset uniquely suited for understanding how a new brewery might compete in Montgomery County's regulatory environment.

### Market Structure

![Market Size by Item Type](Images/1_6_market_size_by_item_type.png)

Montgomery County operates under a control-state model fundamentally different from most US jurisdictions. Alcohol Beverage Services functions as the exclusive wholesaler for all beer, wine, and spirits sold in the county, meaning producers and distributors cannot sell directly to retailers or restaurants. Instead, all products must flow through the county warehouse system before reaching consumers. This regulatory structure explains the overwhelming dominance of warehouse sales, which account for approximately 95% of all recorded transactions, while retail sales constitute only 5%.

This imbalance is not a behavioral anomaly but a structural feature of the controlled distribution model. Bars, restaurants, and independent retailers all source their inventory from ABS warehouses, naturally concentrating transaction volume in the wholesale channel. However, retail sales remain analytically valuable because they reveal consumer-facing demand patterns, price sensitivity, and product preferences that warehouse data alone cannot capture. Understanding both channels provides a complete picture of how products move from distribution to consumption.

Within this structure, beer emerges as the dominant category by volume, particularly in warehouse sales. This reflects both consumer demand for high-turnover beer products and the logistical reality that beer fuels the distribution backbone of Montgomery County's alcohol market. Wine and liquor maintain steady performance but at lower volumes, exhibiting strong correlation with each other while showing weak correlation with beer. This divergence suggests that beer operates according to distinct demand drivers centered on volume and replenishment, while wine and liquor respond to occasion-based and household consumption patterns. The market displays remarkable stability month to month, indicating predictable demand that does not fluctuate dramatically in the available periods.

### Product Mix and Competitive Landscape

![Top 7 Suppliers](Images/2_1_top_7_beer_suppliers.png)

The competitive landscape of Montgomery County's beer market reveals a clear hierarchy that has remained stable from 2017 through 2020. Crown Imports dominates with total sales surpassing 1.73 million dollars, driven primarily by Corona and Modelo Especial brands. Miller Brewing Company and Anheuser-Busch Inc. follow closely, each recording approximately 1.5 million dollars in sales through their flagship products including Miller Lite, Coors, Budweiser, and Bud Light. These three suppliers control the majority of market volume and represent the entrenched leadership tier that any new entrant must contend with.

Below this top tier, Heineken USA captures roughly 880,000 dollars in sales, maintaining a solid premium imported position through Heineken and Amstel Light. The remaining competitive space includes niche and craft players such as Boston Beer Corporation, Diageo North America, and Flying Dog Brewery, each operating at significantly smaller scale but occupying strategically important segments. Boston Beer's performance derives heavily from its Truly Hard Seltzer line rather than traditional beer, demonstrating successful diversification into adjacent categories. Flying Dog Brewery, headquartered in nearby Frederick, Maryland, leverages local proximity and craft credibility through assertively branded IPAs that resonate with regional consumers.

![Top 10 Beer Items](Images/2_2_top_10_beer_items.png)

Product-level analysis reinforces supplier dominance and reveals critical format dynamics. Corona Extra formats account for the highest individual SKU sales, with Corona Extra Loose NR (single 12oz bottles) and Corona Extra 2/12 NR (24-packs) together generating more than half a million dollars. The prevalence of "Loose NR" (non-returnable single bottles) formats confirms a substantial on-premise and trial market where bars, restaurants, and single-serve retail coolers drive initial consumer exposure. Conversely, large multipack formats like Miller Lite 30-pack cans dominate off-premise sales, indicating strong household purchasing for volume consumption. Success in this market requires dual-format distribution: single bottles to establish on-premise credibility and trial, and multipacks to capture off-premise volume once brand awareness is secured.

![Market Share Over Time](Images/2_5_market_share_top_suppliers.png)

Market share evolution between 2017 and 2020 demonstrates low competitive mobility with only two notable shifts. Miller Brewing Company experiences a gradual five-percentage-point decline, sliding from approximately 27% to 22%, mirroring broader national trends of large domestic brewers losing ground to imports and craft alternatives. Boston Beer Corporation shows the inverse trajectory, roughly doubling its market share despite remaining small in absolute terms. This growth validates the viability of craft positioning in this market. Crown Imports, Anheuser-Busch, Heineken, Diageo, and Flying Dog maintain remarkably stable positions, indicating a mature market where established distribution relationships and consumer habits reinforce the status quo.

The competitive analysis reveals a strategic opening: the market is led by premium imported lagers demonstrating that Montgomery County consumers accept higher price points for perceived quality, while craft competitors succeed only through heavy differentiation into either specialized categories (IPAs) or adjacent products (hard seltzers). No major player occupies the position of a premium American-made craft lager that could compete with imports on freshness and quality while offering craft authenticity. This gap represents the ideal positioning for Liberty Brew.

### Seasonality

![Seasonal Sales Trend](Images/1_8_seasonality_total_sales.png)

Alcohol sales in Montgomery County exhibit strong seasonal patterns visible whenever continuous monthly data is available. The year 2019 provides the clearest view, showing sales beginning at a winter minimum in January, rising progressively through February and March, and surging sharply during April and May. A distinct peak emerges in late spring and early summer, with May and June representing the year's strongest months. After a slight dip in July, volumes regain strength in August and October before softening toward year-end without returning to early-winter lows. The pattern repeats in 2020 with even higher absolute levels, showing a steep increase through the first half of the year and a clear maximum in July.

This seasonal structure has direct strategic implications. Beer demand intensifies from late winter through spring, peaks between May and July, and remains elevated into early autumn. A successful product launch must anticipate this cycle by establishing distribution and awareness ahead of the peak season. An April launch allows sufficient time to build on-premise credibility and retail placement before the surge in consumer demand during the summer months. Promotional efforts, experiential marketing activations, and inventory positioning should all align with this demand window to maximize trial and repeat purchase during the period when seasonal consumption naturally drives beer sales upward.

### Demographics

Montgomery County presents an exceptionally favorable demographic profile for premium product positioning. The median household income stands at approximately 125,000 dollars, substantially above both Maryland and national averages, while per capita income reaches about 64,500 dollars. Nearly one-third of households earn above 200,000 dollars annually, and another 30% fall within the 100,000 to 200,000 dollar range. Only 18% of households earn below 50,000 dollars, and the poverty rate remains low at 7%. This income distribution reflects a population with strong purchasing power and ample disposable income for non-essential goods including premium alcoholic beverages.

The age profile centers on a mature working-age population rather than a youth-dominated demographic. With a median age of 40.6 years, the largest cohorts fall between 30 and 59, representing residents in peak earning years likely to have stable discretionary consumption habits. The population under 18 is relatively small, and seniors comprise a modest share, pointing to a balanced structure without extreme skew toward retirees or young families. This demographic sweet spot aligns well with premium craft beer consumption patterns observed nationally.

Montgomery County also stands out as one of the most diverse counties on the East Coast. The population is approximately 39% White, 19% Black, 15% Asian, and 21% Hispanic, with no single ethnic group holding an absolute majority. This diversity has practical implications for beverage preferences and product positioning. Multicultural markets often display wider taste profile ranges and greater openness to trying new or premium products. The diversity supports segmentation opportunities and reduces dependence on any single demographic group's consumption habits, creating a more resilient target market for a differentiated brand.

## Action Plan

### Product Strategy and Positioning

Liberty Brew enters Montgomery County positioned as the premium American-made craft alternative to imported lagers. This positioning directly addresses the revealed gap in the competitive landscape: consumers demonstrate willingness to pay premium prices through their support of Corona and Modelo, yet no American craft brewery competes in this refreshing lager space. Liberty Brew combines the quality and drinkability consumers seek in imports with the authenticity and local appeal associated with American craft brewing.

The product strategy employs a dual-format launch reflecting the on-premise and off-premise dynamics identified in the market analysis. The twelve-ounce single glass bottle in a loose non-returnable format targets bars, restaurants, and retail coolers where trial and visibility drive initial adoption. This format mirrors the extremely successful Corona Extra Loose NR model and enables Liberty Brew to establish credibility in the channel where beer purchases begin. The twelve-pack can format addresses off-premise volume needs, providing a scalable retail presence in grocery stores and liquor shops where household purchasing decisions occur.

Product differentiation extends beyond the core beer through two innovations aligned with consumer values and seasonal patterns. The Liberty Cooler Sleeve, sold separately for two dollars, keeps beer cold longer while introducing rotating monthly designs that stimulate collectability and reinforce brand identity during on-premise occasions. This accessory is particularly powerful when aligned with Montgomery County's clear warm-season sales peak, creating an experiential element that elevates outdoor and social consumption. The Recycle and Reward sustainability program allows customers to return empty Liberty Brew cans at dedicated recycling stations in partner stores, earning between five and ten percent off their next purchase through a receipt-based discount system. This creates shared value by reducing aluminum costs for Liberty Brew, increasing foot traffic for partner retailers, and building environmentally conscious brand loyalty among consumers.

### Pricing Strategy

The pricing model balances premium positioning with the economic realities of Montgomery County's controlled distribution system. Liberty Brew sets the retail twelve-pack price at 22.99 dollars, positioning slightly above mass-market domestic brands but in line with premium imports. After subtracting Maryland sales tax, the pre-tax consumer price becomes 21.09 dollars. Working backward through the mandatory markup chain, retailers require approximately 30% margin, reducing the figure to a wholesale price of 14.76 dollars. Alcohol Beverage Services then applies its typical 25% markup, bringing the landed warehouse cost to 11.07 dollars. After deducting freight from Ohio and federal and state excise taxes totaling approximately 0.57 dollars per twelve-pack, Liberty Brew captures free-on-board revenue of 10.50 dollars.

This revenue structure reveals how tightly the pricing environment is controlled and why cost discipline is essential. Although consumers pay nearly 23 dollars per twelve-pack, more than half that price is absorbed by taxes, retailer margin, and county markup. Liberty Brew's profitability depends entirely on maintaining low cost of goods sold. For the twelve-pack format, manufacturing costs total 3.02 dollars: liquid costs 0.60 dollars, standard aluminum cans with premium gold lids add 1.77 dollars, cartons contribute 0.45 dollars, and labor accounts for 0.20 dollars. This yields a gross profit of 7.48 dollars per unit and a 71% gross margin, well above industry norms for new entrants.

The twenty-four-bottle case for on-premise use costs more to produce due to glass packaging and heavier shipping requirements. Liquid cost doubles to 1.20 dollars, bottles and labeling total 6.00 dollars, carton materials add 0.75 dollars, and labor contributes 0.40 dollars, bringing total cost to 8.35 dollars. Restaurants typically pay 32 dollars per case, which after applying the same markup chain yields free-on-board revenue of 21 dollars. This generates 12.65 dollars profit per case with a 60% margin, comfortably supporting promotional programs.

With fixed operating expenses including sales staff, insurance, warehousing, and marketing totaling approximately 13,500 dollars per month, the break-even point is roughly 1,805 cases monthly. Given Montgomery County's pronounced summer consumption peak and Liberty Brew's competitive yet accessible premium positioning, this target is realistically achievable, particularly if launch timing aligns with seasonal demand drivers.

### Distribution Strategy

Distribution strategy must account for Montgomery County's unique structure where Alcohol Beverage Services acts as the exclusive wholesaler. Because nearly all products flow through ABS warehouses, Liberty Brew focuses first on building credibility in the on-premise channel before expanding into higher-volume retail environments. The launch begins with a curated group of craft-oriented bars, gastropubs, and independent restaurants located in the county's more affluent areas. These establishments serve as ideal trial points because they allow consumers to experience the brand in controlled, high-visibility settings where the Liberty Cooler Sleeve enhances the premium experience around each bottle ordered.

Once brand awareness has been established through on-premise success, the strategy shifts into retail expansion across premium grocery stores, independent liquor stores, and specialty beer and wine shops. These outlets are the engines of take-home volume and present the strongest fit with the twelve-pack can format and its premium gold-top presentation. The expansion does not occur simultaneously across all retail channels but follows a sequenced rollout prioritizing high-traffic, quality-oriented stores where target consumers shop.

To reinforce presence and create additional value for partners, Liberty Brew implements branded recycling stations within participating stores. These stations serve as physical marketing assets that increase visibility, generate foot traffic, and strengthen retailer relationships by offering customers tangible sustainability benefits. The recycling program transforms distribution partners into brand ambassadors who help communicate Liberty Brew's environmental commitment while benefiting from increased customer visits.

### Promotion Strategy

The promotional strategy is fully aligned with the seasonal patterns documented in the market analysis, which consistently show beer sales increasing from early spring, peaking between May and July, and remaining strong through early autumn. Promotion begins in April with an awareness phase titled "A New Taste of American Craft is Coming." This early activity includes Maryland-targeted digital campaigns, a public launch on National Beer Day, and collaborations with local influencers who highlight Liberty Brew's premium design and the Liberty Cooler Sleeve as a high-value lifestyle accessory sold separately for two dollars. Positioning the sleeve as a purchasable add-on rather than an included feature reinforces brand identity while maintaining core product margins.

As demand naturally rises in May, the strategy shifts to trial-oriented activations that bring consumers into direct contact with the beer. Tap takeovers at craft-focused bars, guided tastings in pubs and liquor stores, and loyalty tie-ins through grocery reward programs create multiple touchpoints for discovery. These experiences support the dual-format launch by allowing both the twelve-ounce bottle and twelve-pack can to gain visibility as complementary consumption options. Product differentiation is reinforced through consistent messaging around Liberty Brew's American craft positioning, premium aesthetic, and optional Cooler Sleeve that elevates the on-premise ritual.

The final promotional phase coincides with the summer peak, positioning Liberty Brew as the definitive seasonal beer. Sponsorship of the Gaithersburg Summer Stage serves as the centerpiece of this period, aligning the brand with a high-income, experience-oriented audience. A branded beer garden delivers hands-on showcase opportunities for the Liberty Cooler Sleeve, encouraging purchase-driven engagement through a limited collector program tied to multi-pack sales. Additional initiatives such as seasonal picnic kits or outdoor-themed giveaways further strengthen the connection between Liberty Brew and summer leisure activities. Altogether, these initiatives transform the brand's entry into a seasonally amplified launch that mirrors consumer behavior, addresses competitive gaps, and fits the structural realities of Montgomery County's controlled alcohol market.

## Conclusion

The comprehensive analysis of Montgomery County's beer market reveals a clear and actionable opportunity for Liberty Brew. The county's demographics support premium pricing through exceptionally high household incomes, a mature working-age population in peak earning years, and diverse consumption preferences. The market structure demonstrates proven consumer demand for imported premium lagers, with Crown Imports' Corona and Modelo brands achieving 1.73 million dollars in sales despite operating at higher price points than domestic competitors. Yet no American craft brewery occupies the strategic position of competing directly with these imports on quality, freshness, and premium positioning.

The seasonal dynamics favor a spring launch timed to capture the May through July demand surge, while the controlled distribution model through Alcohol Beverage Services creates a level playing field where relationships and product quality matter more than scale advantages. The dual-format strategy addresses both on-premise trial needs and off-premise volume opportunities, the pricing model achieves 71% gross margins while remaining accessible to target consumers, and the experiential innovations through the Liberty Cooler Sleeve and Recycle and Reward program provide differentiation that extends beyond the liquid product.

Critical success factors include establishing on-premise credibility before retail expansion, timing the April launch to precede seasonal peaks, and maintaining consistent premium messaging backed by tangible innovations that enhance the consumer experience. Montgomery County's affluent and diverse population, proven preference for premium products, and favorable seasonal patterns create an ideal environment for Liberty Brew's market entry, provided execution aligns with the competitive positioning and seasonal demand cycle outlined in this analysis. The financial model demonstrates profitability at realistic volumes, the competitive gap is clearly defined, and the strategic roadmap provides actionable steps for building presence in a mature but opportunity-rich market.

## Full Documentation

The complete analysis is available in the following formats: the full written report (Report.pdf) provides comprehensive 21-page documentation including detailed competitive analysis, financial modeling, and strategic recommendations; the presentation deck (Introducing Liberty Brew.pdf, available separately) offers an executive summary suitable for stakeholder presentations; and the analysis notebook (analysis.ipynb) contains all data processing code, statistical analysis, and visualization generation for full reproducibility.

For questions or additional information, please contact the Group 9 team.