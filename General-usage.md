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