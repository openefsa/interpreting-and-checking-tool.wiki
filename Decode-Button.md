![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

# Decode
Press the decoder button if you want to decode the foodex2 records entered under column “FoodEx2”. This command calls a complex method that generates all the information that will complete the table starting from the written code. 
Note that the algorithms are able to intercept codes written incorrectly and notify the user by a warning written in red under column “Warnings” or under column “Risk”.
If the code contains no errors but this is not found in the database, the user will still be aware of it with a warning that indicates the absence of the code in the db.
In any case, a file is launched opening a command line shell that will call the business rules. Those rules define whether a code has been written correctly or not, perform some analysis on them and then give one of the following results under the “Risk” column:
1. Incorrect structured code or not found into the database (**“ERROR” message on a grey background colour**),
2. Correct code (**“LOW” message on a green background colour**)
3. Correct code but poorly accurate description (**“LOW” message on a yellow background colour**)
4. Correct code but not accurate description (**“HIGH” message on an orange background colour**)
