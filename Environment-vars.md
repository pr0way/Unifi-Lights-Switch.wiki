# Environment vars
I don't describe all the parameters - most of them are self-explanatory. These few are the most important:

|Option|Comment|Example|
|-|-|-|
|AUTOMATION_PLATFORM|Target webhook - it will trigger when automation starts.|https://svrXX.supla.org/direct/xxxxx/execute|
|CLIENTS|List of all MAC addresses of your households's phones separated by a comma|0a:0a:0a:0a:0a:0a,1b:1b:1b:1b:1b:1b|
|TIME_WINDOW|It's a seed for DateTime class object used as a query in SleekDB. It is closely related to the configuration of actual tasks in the **tasks** folder. Example time format you can find in PHP docs [here](https://www.php.net/manual/en/datetime.format.php)|-15 minutes|
|CHECK_COUNTER|Determine how many entries the script checks in the database, considering that you need to generate enough entries (by default, one entry per minute) to meet that requirement.|4|
