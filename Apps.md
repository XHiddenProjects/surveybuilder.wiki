# Apps 

### are a structure of the system, You can build your own. Here is how to do it

1. Download the apps code from here [App_Code](https://github.com/surveybuilder-admin/SurveyBuilder-Apps-code)
2. Extract it (If needed to)
3. Replace all info before adding it into the folder
4. **THIS IS A COPY AND PASTE CODES DO NOT ADD FOLDERS/FILES INTO ANY FOLDER**

***

# Added it in

1. go to "/SurveyBuilder/Builder/SurveyBuilder[Page 2].php"
2. Access it
3. go to line 200 or where it says "<--Apps-->"
4. Scroll down where is says "<--Add Apps below-->"
5. First add the HTML code (read this [replacements.txt](https://github.com/MasterGames2020/SurveyBuilder-Apps-code/blob/master/Get-App-Codes/replacements.txt))
```html 
<li id="Insert-{AppName}" title="{AppName}" onclick="{AppName}()" class="{AppName} apps-config">
<i class="[font-Awesome icon]"></i>  {AppName}
<li class="InfoApp" onclick="{AppName}Info()">Information</li>
<li class="Unistall" onclick="{AppName}Unistall()">Unistall APP</li>
</li>
```

6. Now create a script tag "<script type="type/javascript"></script>" below the HTML code
7. Now add the Info and Uninstall script

```js  
//Info
function {AppName}Info(){
alert("AppName: {AppName}\n\nCreator: {Username} \n\nDescription:[Description]\n\nDependencies: [Dependencies]\n\nLanguages: [Coding_languages_here]\n\nVersion: [version]\n\nNeedsConfig: [Yes/No]"); 
}
```
```js
//Unistall
function {AppName}Unistall(){ 
let confirms = confirm("Are you sure you want to unistall this app?\nWarning it will remove The first {AppName} on your display sheet."); 
if(confirms == true){ 
let find = document.querySelector(".{Appname}-app");
 document.getElementById("Insert-Object").removeChild(find); }
else{ return false; } 
}
```

8. Add your app to "/SurveyBuilder/Builder/Apps/appdata/"

***

9. If your thing is a configurable write this code[Optional]
* Go to "/SurveyBuilder/Builder/Apps/appdata/"
* Add your App there
* Create a file called {AppName}.php

```php
<?php


$file = fopen("{AppName}.{file_type}", "w") or die("Unable to open");

$text = $_POST['configbox'];

fwrite($file, $text);
echo "File successfully been updated!";
echo "<a href='/SurveyBuilder/builder/SurveyBuilder%5bPage%202%5d.php'><button>Back</button></a>";
fclose($file);
?>
```

* you must also go back to "/SurveyBuilder/Builder/SurveyBuilder[Page 2].php", Scroll down to "Configuration" at line 368
* go to select tag or id="token"
* add 
```html
<option value="{AppName}">{AppName}</option>
```
* Go to testCmd() function at line 395
* add
```js
if(x.value == "/app {AppName}"){
$.get(".\\Apps\\appdata\\{AppName}.{file_type}", function(data){

x.value = data;
});
}
```
* Go go to ActionsT() on line 420
* add 
 ```js
if(x.selectedIndex == {currentValue}+1){
y.action = ".\\Apps\\appdata\\{AppName}.php";
}
```


***


10. Now go to "/SurveyBuilder/Builder/App_Insert.js"
11. Add
  ```js
function {AppName}(){
let x = document.createElement("DIV");
let id = prompt("Enter ID");
x.id = id;
x.className = "Apps";
x.className += " {AppName}-app";
let fRam = document.createElement("IFRAME");
fRam.src = ".\\Apps\\appdata\\{AppName}.{file_type}";
fRam.style.width = "100%";
fRam.style.height = "100%";
x.appendChild(fRam);
document.getElementById("Insert-Object").appendChild(x);
```


***

There you go that is how you add your own app