![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

The tool allows you to generate information necessary to check the correctness of alphanumeric codes generated using the Catalgoue browser.
The information are automatically inserted by the tool under the columns with grey background when triggered the decoding function with the 'Decode' button. The other columns, those with a white background, require input from the user.

![](images/11.PNG)

In detail, starting from the columns that require input from the user (those with a white background) we find:
* **Text information (not mandatory):** this column can be used as a free column in which we can insert any additional information. Note that all information entered under this column are not analysed by the tool
* **FoodEx2 (mandatory):** in this column the alphanumeric codes generated with the Catalogue browser should be inserted. When the decoding function is activated, all the records are analysed in order to fill the grey background columns with the related information.

Instead, the columns automatically filled by the tool (these with grey colour) are the following:
* **Re-coded:** detailed description of the code in English
* **Corex:** this column shows the field of the FoodEx2 catalogue that records the role of each food group in data reporting
* **Statef:** this is an attribute of each FoodEx2 code which indicates the level of the food group represented by the term in the food chain, appearing as type of term in the Catalogue browser. There are seven type of terms, namely Natural sources (n), Raw Primary Commodities (r), Raw Primary Commodities derivatives/ ingredients (d), Composite food simple (s), Composite food aggregated (c), Broad or mixed (g), Facets (f)
* **Risk:** in this column the correctness of the code inserted is indicated using one of the following color:
  * _Green:_ the code is correct (can be submitted)
  * _Yellow:_ the code is correct but needs attention on the facets (can be submitted) 
  * _Red:_ the code is not correct (cannot be submitted)
  * _Grey:_ the code is incorrectly structured
* **Warnings:** here are displayed all the information necessary to correct the source code ('FoodEx2'). Some examples are  information about the incorrect structure of the code, or the absence of this in the database.
* **FoodExOldcode:** code conversion using the old SSD structure
* **BaseTerm+ImplicitFacets:** allows us to display the composition of the code by dividing it into baseterm and implicit facets. Please note that the implicit facets are facets which are implicitly part of the baseterm but does are not visible. 
* **S12-ProdCode:** Product Code with SSD1
* **S17-ProdTreat:** Product Treatment with SSD1
* **S13-ProPesti:** Product Pesticide with SSD1
* **S14-ProdText:** Product text information with SSD1
* **Code before changes:** display the code under the 'FoodEx2' column before the decoding process.
