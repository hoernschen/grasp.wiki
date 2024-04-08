Welcome to the grasp wiki!

Here, you can find the documentation for the individual returns from this plugin. The Plugin itself is separated into two different categories:   

## **Impact**
This category is focused on the delivering more insights into how emissions impact our global society. Many of those are currently not acknowledged and hard to grasp when developing software, therefore we want to shed light into a dark chapter of our society, of which vulnerable groups are under heavy pressure.

### **Social Cost of Carbon**
The Social Cost of Carbon (SCC) aims to quantify the economic costs associated with one additional ton of carbon dioxide emissions, encapsulating the net societal impacts such as health issues, environmental degradation, and economic disruptions caused by climate change. By assigning a monetary value to the damages from CO2 emissions, the SCC serves as a critical tool for policymakers and stakeholders to evaluate the effectiveness of climate policies, guide regulatory actions, and prioritize investments in mitigation and adaptation strategies. Essentially, it translates the complex, long-term consequences of climate change into a tangible, economic metric that informs decision-making processes aimed at reducing carbon emissions and mitigating global warming's adverse effects. The practice of taking this specific metric into consideration is called internalizing externalized costs or factors, and is a crucial factor for enabling individuals or organizations to evaluate investments with this additional cost. Interestingly, the SCC increases massively over the years, which in our case are 2020, 2025 and 2050 underlining the crucial aspect that avoiding carbon now is way cheaper than later.<br />
**Usage within this Plugin:** This Plugin chose the 1.5 degrees Celsius target as a basis which aligns with international climate goals, such as those outlined in the Paris Agreement. Limiting global warming to 1.5 degrees Celsius is considered crucial to preventing the most catastrophic effects of climate change, including extreme weather events, significant loss of biodiversity, and substantial risks to global food security and water supply. Therefore, we did not wanted to use the highest possible number, but reflect not only what leaders all over the world already agreed on, but also on a scientific backed goal of avoiding so called tipping points.<br />

Social cost of carbon (2019$/tCO2):

| Scenario    | 2020 | 2025 | 2050 |
|-------------|------|------|------|
| T < 1.5 °C  | 3,557| 4,185|16,552|

Percentage increases:
- From 2020 to 2025: 17.66%
- From 2020 to 2050: 365.34%
- From 2025 to 2050: 295.51%




> [Source](https://www.pnas.org/doi/abs/10.1073/pnas.2312030121): Barrage, L., & Nordhaus, W. (2024). Policies, projections, and the social cost of carbon: results from the DICE-2023 model. Proceedings of the National Academy of Sciences, 121(13), e2312030121.

### **Premature death** due to the climate crisis
Climate change has far-reaching implications for human health and mortality, acting as a catalyst for premature deaths worldwide. This global crisis exacerbates existing environmental and social challenges, leading to an array of health risks and fatalities that are increasingly difficult to ignore. The health impacts of climate change are not evenly distributed, with the poorest and most vulnerable communities facing the greatest risks. These populations are often least responsible for the greenhouse gas emissions driving climate change yet bear the brunt of its consequences, highlighting the issue as not only an environmental challenge but also a matter of social justice and equity. Parncutt emphasizes the human rights perspective, arguing that the unprecedented scale of potential death tolls necessitates action to mitigate climate change at all costs. He suggests that the "1,000-tonne rule" serves as a clear political message to defend human rights and highlight climate change as a primary human rights issue.

[Parncutt, R. (2019). The human cost of anthropogenic global warming: semi-quantitative prediction and the 1,000-tonne rule. Frontiers in psychology, 10, 471526.](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2019.02323/full?fbclid)


### **Displacements** of humans due to the climate crisis
The Connection Between Climate Change and Displacement<br />
Recent studies have illuminated the complex relationship between climate change and the displacement of populations. Climate change, characterized by increasing temperatures, sea-level rise, and more frequent and severe weather events (such as droughts, floods, and hurricanes), significantly affects the habitability of many regions. This environmental degradation can undermine livelihoods, particularly in areas heavily reliant on agriculture and natural resources, leading to forced migration as a survival strategy. The synthesis provided by Kaczan and Orgill-Meyer (2020) in their review underscores the multidimensional nature of this phenomenon, highlighting patterns of migration influenced by factors such as household vulnerability and capability, migration destinations, and the nature of climate shocks.

Calculating Displacement Per Ton of Carbon<br />
The calculation to estimate the number of displaced individuals per ton of carbon emitted, based on the projection of 200 million people displaced upon consuming 500 gigatonnes of carbon, simplifies a highly complex interaction into a quantitative figure. This calculation offers a stark representation of the human impact of carbon emissions, translating abstract quantities of carbon dioxide into potential human costs.

**PLEASE NOTE:** This is a fairly simplistic approach for quantifying a very complex environment. This is done to give this ANY number, it might not be the most precisive one, but any number, at least in the believe of the authors, is better then no number, to get the ball rolling. 

[Kaczan, D. J., & Orgill-Meyer, J. (2020). The impact of climate change on migration: a synthesis of recent empirical insights. Climatic Change, 158(3), 281-300.](https://link.springer.com/article/10.1007/s10584-019-02560-0)

### Missing Impact: 
The IPCC has a VERY HIGH CONFIDENCE for many issues, currently not adressed within this plugin. See issues for inspiration for contributions.
Source: [IPCC Report](https://www.ipcc.ch/report/ar6/wg2/chapter/chapter-7/ch07.html#footnote-001)

## Comparison

This category focusses more on delivering comparable metrics for an amount of carbon emissions. This is either a product or action. For all metrics we searched for research, that views at the whole life cycle of the product or action.

### Bananas

The used source for our calculation analysed the carbon emissions of Ecuadorian bananas consumed in Spain through the whole life cycle (Life Cycle Assessment). The result of the research is **1.28 tons** of CO2eq per ton of banana. The main contributor (22.1 %) for this emissions is the farm stage with significant differences between conventional and organic farming. The main factors for the carbon emissions in banana agriculture are:
* use of synthetic presticides
* use of synthetic fertilizers
* degree of intensity of the agriculture (higher productivity requires higher amounts of chemicals and fuels)
* farm size (implies usually more mechanization and consequently, a higher fuel consumption

Transportation also plays a high role in the carbon footprint of agricultural products

We estimate that one banana has an average weight of 150 g.

[Roibás, L., Elbehri, A., Hospido, A. (2016) Carbon footprint along the Ecuadorian banana supply chain: methodological improvements and calculation tool, Journal of Cleaner Production, Volume 112, Part 4](https://doi.org/10.1016/j.jclepro.2015.09.074)

### Chocolate

The used source for our calculation did a Life Cycle Assessment (LCA) of chocolate based on a systematic review. The raw material production and chocolate manufacturing stage has the highest environmental impact (77 - 97 % of total impacts). Important contributions for the emissions of a bar of chocolate are these 3 ingrediences:
* cocoa
* milk powder
* sugar

Especially milk powder has a big impact. Depending on the chocolate type the research estimates the following values:

| Product         | Emissions per kg |
| --------------- | ---------------  |
| Dark Chocolate  | 1.67             |
| Milk Chocolate  | 4.19             |
| White Chocolate | 4.1              |

We estimate that one bar of chocolate has a weight of 100 g.

[Wang, S., Dong, Y (2024) Applications of Life Cycle Assessment in the Chocolate Industry: A State-of-the-Art Analysis Based on Systematic Review](https://doi.org/10.3390/foods13060915)

### Coffee

Coffee plays especially in programming a big role. There are numerous jokes about how this black liquid is the fuel how programmers transform coffee into code. Over 9.5 billion kg of coffee is produced annually and the demand is expected to triple by 2050. The used source for this calculation did a Life Cycle Assessment (LCA) of coffee and also compares conventional with sustainable farming methods. The origin countries for this research are Brazil and Vietnam with very similar numbers. It divides coffee into 4 life cycle stages (production, transportation, roasting and consumption). The average carbon emission for 1 kg of green coffee is 15.33 kgCO2eq for conventional coffee and 3.51 kgCO2eq for sustainable coffee. The main carbon contributor here is the transportation stage because for roasting the conventional green coffee is transported by plane. One espresso contains approximately 18 g of green coffee, so 1 kg of green coffee makes 56 espresso. Depending on the drink type and the amount of milk used the research estimates the following values:

| Drink          | Conventional   | Sustainable    |
| -------------- | -------------- | -------------- |
| Espresso       | 0.28           | 0.06           |
| Flat White     | 0.34           | 0.13           |
| Cappuccino     | 0.41           | 0.20           |
| Caffee Latte   | 0.55           | 0.33           |

[Nab, C., Maslin, M. (2020) Life cycle assessment synthesis of the carbon footprint of Arabica coffee: Case study of Brazil and Vietnam conventional and sustainable coffee production and export to the United Kingdom](https://doi.org/10.1002/geo2.96)

### Distance

The [transport sector](https://www.iea.org/energy-system/transport) is one of the fastest growing sectors (together with industry) by carbon emissions. Since 1990 transport emissions grew in average 1.7 % per year. To get to net zero emissions by 2050 the sector must fall by more than 3 % per year to 2030. To achieve this strong regulations and investment in the right infrastructure is needed.

The International Energy Agency (IEA) publishes frequently numbers about the Greenhouse gas intensity and average carbon emissions per passenger km and transport type. These numbers are also used by [Google](https://support.google.com/travel/answer/13571996?hl=en) for calculations.

| Transport Type               | average gCO2eq per passenger km |
| --------------               | --------------                  |
| 2- and 3-weelers             | 41.15                           |
| small- and medium-sized cars | 144.65                          |
| large car                    | 193.96                          |
| Buses and minibuses          | 63.37                           |
| Rail                         | 22.35                           |
| Air                          | 122.72                          |

[International Energy Agency (IEA) (2023) Well-to-wheel GHG intensity of motorised passenger transport modes, 2022 ](https://www.iea.org/data-and-statistics/charts/well-to-wheel-ghg-intensity-of-motorised-passenger-transport-modes-2022)