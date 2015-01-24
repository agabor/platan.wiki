# General usage

## Creating your project

* Run Platan, click on "New Project".
* Choose your country, and set the path to save your project. Selecting your country is important because the expense categorization rule are assigned to countries. Currently only a very limited set of are eveilable, and only for Germany.

## Importing your bank statements

* Download your statements from your internetbank account in csv format. Please note that not all banks provide your statements in csv format. The support for other formats is yet to come. If your bank only provides xls/xlsx/ods document, then you can open it in a spreadsheet application and save it as csv.
* Click on "Import" in the middle of the screen or "Import Bank Statements" in the toolbar. The import wizard will appear.
* In the first screen you can set the delimiter and the quote sign corresponding to your csv format. If everything went alright, then these are automatically detected, and you have nothing to do with it. Click next.
* In the next screen you need to tell the software how to interpret your data. You can set the following usages to the columns:
  * Amount (mandatory): The amount of the expense or income given in the appropriate currency.
  * Date (mandatory): The date when the transaction was made. A full date with year, month and day value is neccesarry. The date order should be set approprietly.
  * Description (optional): Usually a longer text describing the purpose of the transaction.
  * Payee (mandatory): The person, company or organization for whom the payment is for.
  * PayeeAccount (optional): The bank account involved in the transaction.
  * Type (optional): Type of the transaction. This field is used to ditinguish between the seperate transaction type, for exampple using a bank automat, making a bank transfer, paying with your card etc ...
Each usage can be assigned to maximum one column. You can see what usages are set to the column in the first row of the table, displayed in blue.
* Click "Finish" when you are done.

## Setting up the rules
If your country has some rules assigned, then you may have some of your statements categorized right after import. You can see a pie chart, where each pie slice represents a category. Clicking on a pie slice will open a table showing which expeses are currently in the given category.
There is a special category, called "other". If you click on this, you can see the uncategorized expenses. You can set your own rules to categorize these, by right-clicking on an expense, and choose "Add rule".
### Example
1. Lets say your land lord is called Herr Müller. Look for an expense in the "other" table where in the payee column stays "Herr Müller". Right-click on this cell, choose "Add rule", and select the rent category. Now all your expenses that was payed for your land lord, are moved to the rent category.
2. Lets say that your bank writes "BANKAUTOMAT" int the type collumn for each cash withdrawal you make. Right-click on the word "BANKAUTOMAT", choose "Add rule", and select the cash category. Now all your cash withdrawals, are moved to the cash category.

## Set category manually
You can move a single statement into a category without creating a rule, by choosing "Set category" instead of "Add rule".