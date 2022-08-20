Loggersetting is the ability to filter action log and trend log by specific settings.<br>
By default you call the loggersetting via **/money loggersetting**.<br>
If only the normal action log or trend log should be called, there are the shortcuts **/money actionlog** and **/money trendlog**.

# The menu
The menu of the logger setting looks like this.<br>
![LS-Gesamt](https://user-images.githubusercontent.com/48923414/103367191-c25f4100-4ac4-11eb-8022-d1a9e1669502.JPG)<br>
In the following explanations, the default icons are taken. It can therefore differ from your menu.

## Default buttons
In order to allow several actions per icon (item in the menu), standard keys were introduced.<br>
There are:
* Left mouse button and right mouse button
* Shift + left or right mouse button
* Q
* Ctrl + Q
<br>The mouse buttons are (usually) always mutual. Means left and Shift + left are always opposite.
Q (And this means the Standdart selection for dropping items in Minecraft) means that you want to reset the parameter on which you click.
Ctrl + Q (Standdart selection for dropping a full stack of items in MC) means you reset **ALL** parameters to their default value.

# Ascending or descending as well as ID or amount parameters.
![LS-Abfolge](https://user-images.githubusercontent.com/48923414/103367214-d5721100-4ac4-11eb-99a6-73afc8332191.JPG)<br>
The redstone fakels trigger two states each.<br>
The rights set how the data is sorted. Once you can have them sorted by ID (chronologically) and once by amount.<br>
The left then refers to the right, because it determines whether the setting of the right facel should be descending or ascending.

# Text parameter
![LS-Text](https://user-images.githubusercontent.com/48923414/103367232-df940f80-4ac4-11eb-8912-2a0d06557135.JPG)<br>
The four text parameters stand for account, client, category and comment.<br>
When clicking on the icons, they refer to a chat text, which suggests a command. Internally, the plugin sets it so that it knows exactly which text parameter is now changed.<br>
All text parameters are case sensitive.<br>
For the account, there are 2 ways to find the account to search. Either you enter their ID as a number, or you enter the account owner followed by the account name. For the client, the name of a player is converted internally to their UUID.<br>
For the category and comment parameters, you can simply type in the word you want to search for. In the comment it makes no difference if the searched word is at the beginning, at the end or in the middle of the sentence. The color code (&...) is also important for the comment. You can also enter whole sentences in the comment.<br>
Of course, the more precise the better.

# Minimum parameter
![LS-Min](https://user-images.githubusercontent.com/48923414/103367247-eae73b00-4ac4-11eb-87ad-698862d1a241.JPG)<br>
The minimum parameter specifies a number, which is taken as minimum for the sorting "Smaller than", "Between" and "Smaller than relative amount".<br>
The **"Less than "** sort is for the action log. There is no maximum parameter specification here. So the sort looks for all entries which are smaller than the specified amount.
The **"Between "** sort is for the action and trend log. Here there is a maximum parameter so it looks for all entries that are between min and max.
The **"Less than relative amount "** is for the trend log. The relative amount is the amount change (without negative sign) from the day itself. So it searches out all amounts that changed less than the specified amount on the day.

# Maximum parameter
![LS-Max](https://user-images.githubusercontent.com/48923414/103367256-f0448580-4ac4-11eb-8c19-97fd66a98cf5.JPG)<br>
The maximum parameter specifies a number which is taken as the maximum for sorting "Greater than", "Between" and "Greater than relative amount".<br>
The **"Greater than "** sort is for the action log. There is no minimum parameter specification here. So the sort looks for all entries which are greater than the specified amount.
The **"Between "** sort is for the action and trend log. Here there is a minimum parameter so it looks for all entries that are between min and max.
The **"Greater than relative amount "** is for the trend log. The relative amount is the amount change (without negative sign) from the day itself. So it will search out all amounts that have changed more than the specified amount on the day.

# First stand parameter
![LS-Erststand](https://user-images.githubusercontent.com/48923414/103367298-018d9200-4ac5-11eb-8bea-26478aa1dd7c.JPG)<br>
This parameter sorts by the initial level, which is greater than the specified amount.<br>
Can be used together with the last level parameter.

# Last stand parameter
![LS-Endstand](https://user-images.githubusercontent.com/48923414/103367308-094d3680-4ac5-11eb-93d8-1124619e3235.JPG)<br>
This parameter sorts by the last level, which is less than the specified amount.<br>
Can be used together with the start level parameter.

# Output
![LS-Ausgabe](https://user-images.githubusercontent.com/48923414/103367331-15d18f00-4ac5-11eb-86bf-bcf05c12149c.JPG)<br>
For the output of the now sorted values, there are four possibilities.<br>
For action and trend log, chart, graph and the normal log are available.<br>
The **normal log** simply returns all values in characters.<br>
![LS-Aktionlog](https://user-images.githubusercontent.com/48923414/103369567-c2fad600-4aca-11eb-9db6-a81f5f1d8ec4.JPG)<br>
Action log on top, trend log on bottom<br>
![LS-Trendlog](https://user-images.githubusercontent.com/48923414/103369605-e291fe80-4aca-11eb-9949-c8be9a44b603.JPG)

The **Diagram** puts all values into a bar chart, which works with relative (percentages) and shows up to 10 days/transactions.<br>
![LS-Diagram](https://user-images.githubusercontent.com/48923414/103369624-ec1b6680-4aca-11eb-9227-e81ce9a4e8b4.JPG)

The **graphic** puts all value into a dot plot, which works with absolute values and shows up to 25 days/transactions.<br>
![LS-Grafic](https://user-images.githubusercontent.com/48923414/103369639-f6d5fb80-4aca-11eb-9e8d-b04aeb86f9e0.JPG)

The **barchart** is only available for the action log. It adds up all transactions of the last 13 months (The current month as well as the last year) and shows per month the income as well as the expenses as well as again in the total.<br>
The percentages are separated into negative and positive and have nothing in common with each other. They show only, how much income or expenditure in percentage on the year was in this month.
![LS-Barchart](https://user-images.githubusercontent.com/48923414/103369659-ff2e3680-4aca-11eb-954a-40fef4761fbe.JPG)

# Preferences
![LS-Voreinstellungen#](https://user-images.githubusercontent.com/48923414/103367341-1d913380-4ac5-11eb-84ac-5fce0c79d65d.JPG)<br>
The presettings, represented as books, are quasi memory places aroundd Certain sortings to store and later load.
The thereby saved sorting is displayed under the book and thus differs from the current sorting (Which are otherwise displayed under all other items.)<br>
To overwrite a preset, this must first be deleted.