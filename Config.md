# Config

Configuration is the best way to make your survey fluid and more protective. This effects everyone and only work it this is set to "Online Building mode" meaning that users can build on it. 

***

Main Config code:

```js
	//Set Variable here
var Allow_Banner_display = true; //Allow to display SurveyBuilder footer(banner)
var Allow_Console_attribute = true; //Enables the Console Log
var Allow_Pop_up = false; //Allow alert_box to popup when a user joins
var limit_list = ["not"]; //Removes any category on your choice. 
var Allow_Inspect_element = true; //Allows users to use the Inspect Element
var Allow_location_tracking = false; //Allows you to know there location.. sends this to the console.
var Allow_API_config = [false,"{URL}"]; //Enables a password that works only when a API is enabled. Password will popup when a player joins.
var get_users_lang = true; //Gives the user lang. to the console
var get_users_platform = true; //Give the users platform to the console.
var get_users_usersAngent = true; //Give the users userAgent to the console.
var test_users_cookieEnable = true; //Displays if the console should replay back if the cookie was enable
var Collect_IP = false; //The Console will display there IP_address. 
var Allow_cPanel = true; //Allow's users to have cPanel
var maxTitle = 25; //Change the length of the title
var username = ""; //Enter username here 
var banIP = []; //Enter IP adderess here
var Enable_Config_File = "Enable"; //- Use 'Enable' to enable this or type 'Disable'  this will allow config to activatet. - This will return false;
var Allow_Database = "mySQL"; //- this supports [mySQL] --SQLite is not supported-- or set to [false] to disable SQL database, this will require you to have a SQL server if using 'mySQL'
var redirFormLink = "false"; //Enter URL to execute the form to add. Use 'false' to deny action
var Allow_ad_blocker = false; //Gives an error if a person is using any ad-blockers


 
```

Just chance these an you should be alright

***

Some things might need to be might be changed, these are changed(added/removed)
* limit_list
* banIP

limit_list code: line: 134

```js
document.getElementById(limit_list[{currentValue}+1]).hidden = true;
```

banIP code: line: 239

```js
if(banIP[{currentValue}+1] === data.ip){
setInterval(function(){alert("Your account is banned");}, 0);
} 
```