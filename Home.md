LENDING CLUB CASE STUDY

A company wants to understand the driving factors (or driver variables) behind loan default, i.e. the variables which are strong indicators of default. The company can utilize this knowledge for its portfolio and risk assessment.

In this case study, we would use Exploratory Data Analysis to understand how consumer attributes and loan attributes influence the tendency of default.

Approach to the Loan Default analysis:
STEP 1: Data understanding and Data Cleaning

* Imported Loan.csv file into “loan” dataframe.
* Explored the data columns and checked the percentage of the columns containing Null Values.
* Created a User Defined Function to clean the Data. The function performed the below tasks:
* Drop Columns which have more than 90% Null values.
* Identify invalid or junk values and replace them with appropriate values.
* Convert the data columns to correct data types (as required by the analysis).
* Also, drop some missing records.
* We also created a user defined function to standardize the values by mapping them to more consistent and intuitive units/scale.
* Unique key field was identified in loan dataframe– id field
* Statistically analyzed the data distribution of Interest Rate, Funded Amount by investors, derogatory public records , open credit lines and Annual Income of borrowers – by using Describe() and plotting Box plot.
* Based on the above distribution analysis, we could not see any anomalous values .



STEP 2: Univariate Analysis

* Plotted the Distribution Plots for – Loan Status, Term, Grade and Loan Purpose. 
* We binned below continuous variables below in order to map them into more consistent units and plotted count plot to understand their distribution:
1. * Interest Rate.
1. * Debt to Income Ration (DTI).
1. * Funded Loan amount.
1. * Borrower’s Annual Income
* Plotted bar plots for below variables to analyze their distribution w.r.t Default Rate.
1. * Home Ownership
1. * Term
1. * Loan Year
1. * Grade , Subgrade
1. * Purpose
1. * Employment Length
1. * DTI
1. * Revolving Util
1. * Annual Income
1. * Open Credit Lines
1. * Derogatory Public records
1. * Verification status
* Lastly, we performed segment univariate analysis by grouping the variables and aggregating the count w.r.t loan status.

STEP 3: Bivariate Analysis

* Plotted bar plots to analyze below variables:
1. * Term variable w.r.t Default Rate and Interest Rate.
1. * Employment Length variable w.r.t Default Rate and Interest Rate.
1. * Top 5 Loan purpose w. r. t Default Rate and Term.
1. * Top 5 Loan purpose w. r. t Default Rate and Emp Length.
1. * Term variable w.r.t Default Rate and Borrower's Annual Income.
1. * Employment Length variable w.r.t Default Rate and Borrower's Annual Income.

* Plotted Pair plot to identify distribution and trend of a variable w.r.t to other variables.
* Generated several heat maps to reveal the correlation between variables and default rate.
* Additionally, created a multi variate correlation heatmap to reveal the positive or negative correlation among the variables.
* Lastly, created a user defined function to calculate the difference of maximum and minimum Default Rate for each variable to highlight key performing indicator in loan default analysis – Higher Difference, Better Indicator.

CONCLUSION
Important Indictors for Loan Defaulting by Borrowers:

By conducting Univariate Analysis (Distribution plots and Bar plots), Bivariate Analysis & Multivariate Analysis(Correlation Heatmaps, bar plots, pair plots and pivot tables) and deriving new metrics, we could identify the below important key performing indicator in Loan Default Analysis:

TERM
INTEREST RATE
GRADE / SUBGRADE
DTI
ANNUAL INCOME
FUNDED LOAN AMOUNT
REVOLVING UTILIZATION


