A widget is a folder containing a list of files inside, for more information on the widgets folder structure you can read our [dedicated topic](https://github.com/suricate-io/widgets/wiki/Repository-architecture). 

# Mandatory Files

## **Description.yml**
_File used to describe the widget._ <br />

```yml
# Example of this file with all the fields
name: Gitlab Users
technicalName: gituser
description: Widget used to display the current number of user in gitlab
info: This is a warning message
delay: 300
timeout: 60
libraries:
  - d3.js
  - timeknots.js
```

You'll find below the full list of possible params in this file:

| Param         | Required | Description |
| -----         | -------- | ----------- |
| name          | true     | The widget name display to the user |
| technicalName | true     | The name as unique key in the backend to indentifie your widget |
| description   | true     | A description of your widget (Utility, Goal, ...) |
| info          | false    | Tell to the user if they need a particular context to use it |
| delay         | true     | This is the time (in seconds) between two updates of your widget (in seconds). <br /> You also have the possibility to set it at -1 if the widget don't need to launch the script.js file. |
| timeout       | false    | Timeout in seconds on the widget execution (prevent infinity loop for example) |
| libraries     | false    | A list that contains every external JS libraries that's needed to use your widget <br /> You can also add anothers in the libraries folder at the root of the project |

## **Params.yml**
_This file describe every params needed by your widget_ <br />

The params will be displayed to the user once the widget has been selected to create its own instance, and you can use them in the _script.js_ file and _content.html_ file <br />

Certain rules must be respected:
   - Your file should **always** start by **widgetParams:**
   - Then you have put your params as a yaml list (see an example below)  

```yml
# This an example on how to set params
widgetParams:
  -
    name: 'SURI_TITLE'
    description: 'Widget title'
    type: STRING
    usageExample: 'Number of job'
    required: false
  -
    name: 'SURI_PERIOD'
    description: '"Period type" to retrieve data (YEAR,MONTH,WEEK,DAY)'
    type: COMBO
    possibleValuesMap:
      -
        jsKey: 'YEAR'
        value: 'YEAR'
      -
        jsKey: 'MONTH'
        value: 'MONTH'
      -
        jsKey: 'WEEK'
        value: 'WEEK'
      -
        jsKey: 'DAY'
        value: 'DAY'
    required: true
  -
    name: 'SURI_NB_PERIOD'
    description: 'Number of "period type"'
    type: INTEGER
    defaultValue: '1'
    required: true
  -
    name: 'SURI_VIEW'
    description: 'View or sub view url'
    type: STRING
    usageExample: 'https://jenkins.com/jenkins/view/SC/view/PCR/ or view/SC'
    required: false
  -
    name: 'SURI_JOB_TYPE'
    description: 'Job type to filter (All, Generic)'
    type: COMBO
    possibleValuesMap:
      -
        jsKey: 'All'
        value: 'All'
      -
        jsKey: 'GEN'
        value: 'Generic'
    required: true
```

You'll find below the full list of possible params in this file:

| Param             | Required | Description |
| ----------------- | -------- | ----------- |
| name              | true     | The variable name, this variable must start with _SURI__ and it can be used directly in **script.js** and **content.html** files. It hold the value set by the user. |
| description       | true     | This is the description of the expected value, it will be display has input label to the user |
| type              | true     | The data type of your param <br /> This is the full list of params (it need to be set in uppercase): <ul><li>**STRING:** Display an Input type string</li> <li>**SECRET:** Display an input type password </li> <li>**BOOLEAN:** Display a checkbox</li> <li>**INTEGER:** Display and input type integer</li> <li>**COMBO:** Display a select</li> <li>**MULTIPLE:** Display a select with checkbox</li> <li>**FILE:** Display file upload field</li> </ul> |
| possibleValuesMap | false    | It has to be set if the _type_ of your param is **COMBO** or **MULTIPLE**. <br />  There is two informations to set: <ul><li>**jsKey:** This value used in the _script.js_ file</li> <li>**value:** This is the related value displayed to the user</li></ul>|
| defaultValue      | false    | If the param need a default value put if there |
| usageExample      | false    | An example on how to fill this param |
| required          | true     | If the param is required |

## **Script.js**<br/>
The widget script is launched by the backend (not in the browser).<br/>
Your script must define on top all variables required by the user for your widget
<u>Documentation</u>
```
// SURI_XXX::FIELD_LABEL::TYPE::PLACEHOLDER::REQUIRED
```
| Varibale | Description |
| -------- | -------- |
| SURI_XXX | The variable name, this variable must start with SURI_ and it can be used directly in script.js and content.html files  |
| FIELD_LABEL | Your field label   |
| TYPE | Variable type STRING&#124;SECRET&#124;BOOLEAN&#124;INTEGER&#124;FILE&#124;COMBO&#124;MULTIPLE  |
| DATA | Field data used as placeholder, as list of value when type is COMBO or MULTIPLE 'KEY:VALUE,KEY2:VALUE2,...' or used as file type regex for FILE  |
| REQUIRED | Indicate if the field is required (REQUIRED by default) REQUIRED&#124;OPTIONAL   |

<u>Exemple:</u>

```
// SURI_TOKEN::Gitlab token used to access to the admin API (Settings > Access token)::SECRET::Gitlab > Settings > access tokens > Generate new
```

:warning: Information
* Your script must define a function named **run**
* In your script all data returned in the function run **must be in JSON**
* Two variables are injected in the script
    * SURI_PREVIOUS - it conatains the previous data stored by the last widget execution
    * SURI_INSTANCE_ID - it contains the id of the widget instance
    
In your script, prefer declaring a global account to access to all webservices. Your constant must start with WIDGET_CONFIG_.

<u>Exemple:</u>

```javascript
// SURI_DELAI::Span time to compare widget data in hours::INTEGER::24
//
function run (){
    // previous data
    var data = JSON.parse(SURI_PREVIOUS);
    var number = Packages.call("https://gitlab.com/api/v4/users", "PRIVATE-TOKEN", WIDGET_CONFIG_GITLAB_TOKEN, "x-total");
    if (number == null) {
        if (data.currentValue == null){
            return data;
        }
        number = data.currentValue;
    }

    if (data.old == undefined) {
        data.old = [];
    }

    if (data.old.length != 0){
        if (data.old[0].time < new Date().getTime() - SURI_DELAI * 3600000) {
            data.old.shift();
        }
    }

    var value = {};
    value.data = data.currentValue;
    if (isNaN(value.data)){
        value.data = number;
    }
    value.time = new Date().getTime();
    data.old.push(value);

    data.currentValue = number;
    var diff = (((number - data.old[0].data) * 100) / data.old[0].data);
    if (isNaN(diff)){
        diff = 0;
    }

    if (data.currentValue ==null){
        data.old.shift();
    }

    data.difference =  diff.toFixed(1) + "%";
    data.arrow = diff == 0 ? '' : (diff > 0 ? "up" : "down");

    return JSON.stringify(data);
}
```










### **Content.html**<br/>
_This file is used to display the widget on a dashboard._ <br />

It contains the HTML code of the widget.<br />
```html
<!-- Example of an HTML widget file -->
<div class="grid-stack-item-content-inner">
    <h1 class="title">Gitlab users</h1>
    <h2 class="value">{{currentValue}}</h2>
    <p class="change-rate">
        <i class="fa fa-arrow-{{arrow}}"></i><span>{{difference}}</span>
    </p>
</div>
<p class="more-info">#Number of user</p>
```
- It's a template so you can define or display conditional content with mustache [(Documentation)](https://mustache.github.io/mustache.5.html)
- You can use variables : 
   - Define in the **params.yml file** of the widget 
   - Define in the **description.yml file** of the related category.
   - For every widgets the variable **SURI_INSTANCE_ID** is also available, this a unique id that identify this widget instanciation in the dashboard page.  So if you need to select this widget on an inline JS or CSS you can use the css selector class **.widget-{{SURI_INSTANCE_ID}}** .

To avoid the html escape of a mustache value, you can used {{{key}}} with three brackets<br/>
You can find the [Mustache template engine documentation](http://mustache.github.io/mustache.5.html) to use more tags type.

- If you need to use inline Javascript for some treatment you can do it in this file.
```javascript
// Example of inline JS
<script>
    $(function(){
        function updateDate() {
            $(".clock.widget-{{SURI_INSTANCE_ID}} .date").html(moment().locale(navigator.language || navigator.userLanguage).format('DD MMMM YYYY'));
            $(".clock.widget-{{SURI_INSTANCE_ID}} .time").html(moment().format('HH:mm:ss'));
            setTimeout(updateDate, 500);
        }
        updateDate();
    });
</script>
```




### **style.css**<br/>
File used to display widget style.<br/>
it's a pure css style file.<br/>
All widget syle must be prefixed by ".widget.< technicalname >", the technicalname must be defined in the description.yml.<br/>


# Optional Files



