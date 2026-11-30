# Customer Feedback Analyzer

## Project Overview

The Pitcher Perfect Workbook was created as an exercise to explore four questions answered on the ![Pitcher Perfect Insights](ProjectFile/Pitcher%20Perfect%20Insights.docx)
## Problem Statement

In this Case Study I was placed on the role of a Product Manager at the eponymously named Pitcher Perfect beer distributor. This sets up the business problems that I will address on the insights document.

To answer the questions posed by the Case Study, I was to derive calculated fields to discover relationships in the data and then present my findings in a verbal presentation.

## Data

All the data was derived from a cleaned Excel file with all the columns needed to start analysis.

Additional data transformation in Tableau was done in the form of Calculated Fields and Parameters.
Findings were organized into Dashboards and then Tableau Stories.

## Methodology

The techniques incorporated into the analysis were:

- **Calculated Fields:** Created to derive correlation coefficients and weighted popularity scores.
- **Parameters:** Used in conjunction with specific calculated fields to better control the presentation.
- **Linear Regression:** Analytical technique to help reveal relationships between variables.


## Model Outputs and Data Visualization

### Dashboard 1: Popular Beer Styles

Meant to help understand what beer styles are the most popular among consumers and to understand if popularity varies Alcohol by Volume, Beer Body and Bitterness.

Arranged three worksheets: 
- A Bar Chart arranging beer styles based on a composite popularity score in descending order.
- A Scatterplot comparing the composite popularity score with Average value of a specific beer characteristic, controlled by a parameter.
- A text box breaking down the details on the currently selected beer style.

![Dashboard 1](screenshots/Story%201-1.png)

### Worksheet: Correlation of Overall Score with Sensory Characteristics

Meant to help understand the importance of aroma and other sensory characteristic of beer to the overall review score given to the beer.

A single bar chart with a series of calculated fields comparing the correlation coefficient of the overall score with the score given to a specific sensory characteristic.

![Worksheet](screenshots/Story%201-2.png)

### Dashboard 2: What Impacts the Body

Meant to help understand what the relationship between sweetness and body is. It also meant to help understand what impacted beer body the most.

Arranged three worksheets:
- A Scatterplot comparing the average body of individual beers with a selected predictor variable using correlation coefficients
- A Bar chart directly showing the overall correlation of each beer characteristic to the beer body.
- A text box showing the r value and denoting the correlation strength of the selected correlation.

![Dashboard 2](screenshots/Story%201-3.png)

### Dashboard 3: 

Meant to help explore other potential relationships of interest that can help gain a better understanding of the bigger picture.

Arranged three worksheets:
A Bubble Chart comparing the number of Beer Styles to the Weighted Satisfaction rating given to the company that produced it.
A Scatterplot comparing the weighted satisfaction rating to the number of reviews received by a company
A Boxplot chart showing the distribution of the overall ratings each company's beer has.

![Dashboard 3](screenshots/Story%202-1.png)

## Data Insights

From the analysis conducted, the following insights were derived:

- ABV, Body, and Bitterness appear positively associated with popularity, but we cannot conclude that increasing any one characteristic would make a beer style more popular.
- Taste is the characteristic most closely associated with higher overall ratings in this dataset, though correlation alone cannot establish its independent contribution to the score.	 
- With this I have found that most characteristics have a positive correlation with three exceptions: Fruits, Salty, Sour.
- Sweetness shows a moderate correlation to body r of 0.459 while Maltiness seems to have the strongest correlation at an r of 0.754.
- Number of beer styles and quantity of reviews correlate positively with customer satisfaction.

## Limitations

- No business operational data is given in this dataset, so overall review score is the primary indicator of popularity.
- The correlation coefficients used can only suggest an association between the measured characteristics, but isolate no causes.
- The attitudes gleaned from customer reviews may not align with the customer's actual behavior.
  
The data, while informative tells me there is more to this than can be immediately seen.

## Conclusion

The analysis provided helpful insights that can provide insights to the discussion questions from the Case Study. 
The trends are clear, and they offer meaningful observations that can progress the business problems in the scenario our Case Study takes place in.

