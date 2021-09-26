# Welcome to the SearchMyData App wiki!
### Index
1. [Description](https://github.com/AMProduction/SearchMyData/wiki/_new#1-description)
2. [Software requirements](https://github.com/AMProduction/SearchMyData/wiki/_new#2-software-requirements)
3. [Changelog](https://github.com/AMProduction/SearchMyData/wiki/_new#3-changelog)
4. [How to use](https://github.com/AMProduction/SearchMyData/wiki/_new#4-how-to-use)  
***
## 1. Description
The app gives the possibility to perform a search into the Ukrainian government Open data portal datasets.  
At this moment (end of November 2021) integrated the missing person register and the wanted person register.  
A search could be performed in any of the three languages: Russian, Ukrainian, and English. Results are showing only in English.
To avoid overwhelming screen output the first 10 results are shown. Whole results datasets are saving into HTML files.

***
## 2. Software requirements
* Python 3.7+
* MongoDB 5.0+

***
## 3. Changelog
### v1.0. First release. 26/09/2021
* JSON downloading, parsing, and saving into MongoDB
* Full-text search into datasets
* Search results datasets are saving into HTML files
* Integrated [the missing person register](https://data.gov.ua/en/dataset/470196d3-4e7a-46b0-8c0c-883b74ac65f0) and [the wanted person register](https://data.gov.ua/en/dataset/7c51c4a0-104b-4540-a166-e9fc58485c1b).  
* A full-text search could be performed in any of the three languages: Russian, Ukrainian, and English. Results are showing only in English.
* Manual refreshing datasets
* Errors handling
* Full logging
* Built-in managing database operations: creating/truncating collections, creating/deleting text indexes
* Showing datasets the last update date

***
## 4. How to use