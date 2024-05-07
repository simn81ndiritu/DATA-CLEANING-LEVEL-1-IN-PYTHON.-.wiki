# # DATA CLEANING LEVEL 1 IN PYTHON.

One of the most glamorous moments in any data analysis project is when you have a set of data that contains all the data you need in the right format. However, this is not always the case. To effectively meet this goal, one has to do at least one of the following:
1. Collect the required data for the analysis.
2. Do a vast data integration from different data sources.
3. Clean the data.
4. Get a dataset that contains everything that you need.

However, how one gets the data notwithstanding, data cleaning remains a crucial step in the data preprocessing pipeline. Data cleaning involves identifying and rectifying issues in your dataset to ensure that your data is at its best for the analysis at hand. In this tutorial, we will go through the data-cleaning process from a raw perspective to analyzable data using Python and Pandas modules. We will use sample datasets and address issues that arise from unprofessionally collected data to present the data in a data frame. 

We will divide our data cleaning into three levels. 
1. Level 1: Format your data into a table.
2. Level II: Unpack, restructure and reformulate the table.
3. Level III: Evaluate and correct the values.


## Data cleaning level 1: Format your data into a table.

Having data that is level-one cleaned can be very rewarding. For data to be said to be level-one cleaned, it should have the following characteristics: 
1. It should be in a standard and the most preferred structure. 
2. It should have codable and intuitive column titles.
3. Each row should have a unique identifier. 

## Data cleaning: Example 1.

Assuming you are to do some data analysis of speeches by the 45th president of the United States, Donald Trump, The data is in text format in a folder that the following speeches, as shown in the image below.

<img width="488" alt="image" src="https://github.com/simn81ndiritu/DATA-CLEANING-LEVEL-1-IN-PYTHON.-/assets/158143332/4ee55d15-84db-44b3-8c38-d98cde32d971">


To download, click here: https://github.com/simn81ndiritu/data-cleaning-level-1-Donald-Trump-speeches-

Though the above data is well-named, data analysis is impossible in the above format. With a quick view, one realizes that the city name comes first, then a three-letter month's name, followed by the day (a single or double-digit figure), and finally the year (a four-digit figure). When breaking down the details for analysis, this naming order is of help. 
For data analysis level 1, our goal is to formulate the data. To do this, we will. Access the data, create a placeholder for our data., and then put the data into the data frame.  

## Accessing the data.
 To access the file names for analysis, we will use an OS module function list. In this example, we will be using Jupiter notebook

`from os import listdir`

`FileNames = listdir('C:/Users/niste/OneDrive/Desktop/speechs')`

`Print(FileNames)`

`Output `


`['BattleCreekDec19_2019.txt', 'BemidjiSep18_2020.txt', 'CharlestonFeb28_2020.txt', 'CharlotteMar2_2020.txt', 'CincinnatiAug1_2019.txt', 'ColoradorSpringsFeb20_2020.txt', 'DallasOct17_2019.txt', 'DesMoinesJan30_2020.txt', 'FayettevilleSep19_2020.txt', 'FayettevilleSep9_2019.txt', 'FreelandSep10_2020.txt', 'GreenvilleJul17_2019.txt', 'HendersonSep13_2020.txt', 'HersheyDec10_2019.txt', 'LasVegasFeb21_2020.txt', 'LatrobeSep3_2020.txt', 'LexingtonNov4_2019.txt', 'MilwaukeeJan14_2020.txt', 'MindenSep12_2020.txt', 'MinneapolisOct10_2019.txt', 'MosineeSep17_2020.txt', 'NewHampshireAug15_2019.txt', 'NewHampshireAug28_2020.txt', 'NewHampshireFeb10_2020.txt', 'NewMexicoSep16_2019.txt', 'OhioSep21_2020.txt', 'PhoenixFeb19_2020.txt', 'PittsburghSep22_2020.txt', 'TexasSep23_2019.txt', 'ToledoJan9_2020.txt', 'TulsaJun20_2020.txt', 'TupeloNov1_2019.txt', 'WildwoodJan28_2020.txt', 'Winston-SalemSep8_2020.txt', 'YumaAug18_2020.txt']`


## Creating a placeholder for our data.
Next, we need to create a placeholder for our data. In this step, we need to imagine what our dataset would look like after the level 1 data-cleaning process is complete. We want to have a data frame that will contain the names of each file and its content. The following code uses the Pandas module to create this placeholder:  

`import pandas as pd`

`speech_df = pd.DataFrame(index=range(len(FileNames)), columns=['File Name','The Content'])`

`print(speech_df.head())`

`output`

`  file_name content`

`0       NaN     NaN`

`1       NaN     NaN`

`2       NaN     NaN`

`3       NaN     NaN`

`4       NaN     NaN`
## Put the data into the data frame. 

Lastly, we need to open each speech file and insert its content into the data frame (speech_df) we created in the previous step. The following Python code loops through the elements of FineNames. As each element is the name of one of the files that can be used to open and read the file, we can use the open() and .readlines() functions here:

`for i,f_name in enumerate(FileNames):`

`f = open('Speeches/' + f_name, "r", encoding='utf-8')`

`f_content = f.readlines()`

`f.close()`

`speech_df.at[i,'file_name'] = f_name`

`speech_df.at[i,'content'] = f_content[0]`

`Speech_df.head()`


`Output `


  | file_name | content
-- | -- | --
0 | BattleCreekDec19_2019.txt | Thank you. Thank you. Thank you to Vice Presid...
1 | BemidjiSep18_2020.txt | There's a lot of people. That's great. Thank y...
2 | CharlestonFeb28_2020.txt | Thank you. Thank you. Thank you. All I can say...
3 | CharlotteMar2_2020.txt | I want to thank you very much. North Carolina,...
4 | CincinnatiAug1_2019.txt | Thank you all. Thank you very much. Thank you ...




Eventually, our data is level-one clean, that is, it has the three characteristics required:

a)Data is in a standard data structure: We have our data in a data frame.
b)Codable and intuitive column titles: Our columns are  “ file_name” and “content".  We can now access our columns by either df['ColumnName'] or df.ColumnName.
c) Each row has a unique identifier. 

`print(speech_df.index)`

`output`

`RangeIndex(start=0, stop=35, step=1)`
