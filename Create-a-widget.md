## 🚁 Overview

A widget is a folder containing: 
* A "content.html" file that displays the widget in a pretty format. This is the tile that will be displayed in the Suricate dashboards
* A "description.yml" file that describes the widget
* A "image.png" file to associate an image to the widget in the Suricate application
* A "params.yml" file that describes the parameters of the widget
* A "script.js" file that contains the business logic of the widget in JavaScript
* A "style.css" file that contains the CSS style of the widget to apply to the HTML

For more information, check the [widgets repository architecture page](https://github.com/suricate-io/widgets/wiki/Widgets-repository-architecture).

## 📄 **Content.html**

This file displays the widget on Suricate dashboards and give the tile aspect to the widget. It contains the HTML code of the widget.

```html
<a href="{{WIDGET_CONFIG_JIRA_URL}}/jra/issues/?jql={{SURI_JQL_ALL}}" class="link" target="_blank">
    <div class="grid-stack-item-content-inner">
        <h1 class="title">{{SURI_TITLE}}</h1>
        <input type="text" value="{{value}}" class="dial" data-min="0" data-max="100" data-displayInput=true data-angleOffset=-125 data-angleArc=250 data-inputColor="rgb(255, 255, 255)" data-readOnly=true data-bgcolor="rgba(0, 0, 0,0.55)" data-fgcolor="rgb(255, 255, 255)"/>
    </div>
    {{#displayCount}}
	<br>
	<p class="more-info">Jira Nb : {{valueCountSelect}} / {{valueCountAll}}</p>
    {{/displayCount}}

    <script>
        $(function(){
            $(".widget-{{SURI_INSTANCE_ID}} .dial").knob({
                'format' : function (value) {return value+'%';}
            });
        });
    </script>
</a>
```

This file is a template that will be compiled with [Mustache](https://mustache.github.io/mustache.5.html) so feel free to use the provided directives to: 
* Display data computed by the Back-End from the "script.js" file
* Display parameters from the "params.yml" file or the "description.yml" file of the related category
* Display conditional content

Note: The variable **SURI_INSTANCE_ID** is available. This a unique ID that identifies the widget instanciation on a dashboard. So, if you need to select the widget to use it in JavaScript or CSS, you can use the selector **.widget-{{SURI_INSTANCE_ID}}**.

As in the example above, it is possible to add custom JavaScript or calls to JavaScript libraries for some additional treatments.

```javascript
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

## 📄 **Description.yml**

This file describes the information about the widget.

```yml
name: Progression
description: Widget used to display the release progression from Jira. Count the number of closed Jiras against the total amount of Jiras.
info: To use this widget, you must first add the jira user 'mt_dev' as viewer of your project
technicalName: jirameter
delay: 500
timeout: 60
libraries:
  - knob.js
```

You'll find below the full list of possible params in this file:

| Param         | Required | Description |
| -----         | -------- | ----------- |
| name          | true     | The name of the widget to display in Suricate. |
| technicalName | true     | The primary key of the widget. Used by the Back-End to uniquely identify a widget. |
| description   | true     | A short description about the widget. What it does ? |
| info          | false    | Usage information about the widget. What the user have to manually do so the widget can work. |
| delay         | true     | Duration (in seconds) between each update of the widget. <br /> Can be set to -1 if the widget does not need to start the _script.js_ file. |
| timeout       | false    | Timeout duration (in seconds) for the widget execution. Force the stop of the widget if it exceeds this duration. |
| libraries     | false    | A list that contains the names of all the external JavaScript libraries that are required by the widget. <br /> The libraries have to be manually imported into _libraries_ folder at the root of the widget repository. |

## ♐ Image.png

An image to be associated with the widget. The image will be displayed in the Suricate application.

## 📄 **Params.yml**

This file describes the parameters of the widget.

The parameters are displayed in the Suricate application when the user selects the widget to add it to a dashboard. The user can set values to the parameters directly from the application. Then, the parameters can be used in the _script.js_ file or the _content.html_ file.

Some rules have to be respected:
* The file should always start with the "**widgetParams:**" keyword
* The parameters have to be described after this keyword as a YAML list format 

```yml
widgetParams:
  -
    name: 'SURI_TITLE'
    description: 'Widget title'
    type: TEXT
    usageExample: 'My title'
    required: true
  -
    name: 'SURI_COMBO'
    description: 'This is a combo box'
    type: COMBO
    defaultValue: 'key1'
    possibleValuesMap:
      -
        jsKey: 'key1'
        value: 'value1'
      -
        jsKey: 'key2'
        value: 'value2'
    required: true
  -
    name: 'SURI_NUMBER'
    description: 'This is a number'
    type: NUMBER
    defaultValue: '15'
    required: true
```

Here is the full list of available parameters for the _params.yml_ file:

| Param             | Required | Description |
| ----------------- | -------- | ----------- |
| name              | true     | The name of the variable. It has to start with the keyword "_SURI__". Then the variable can be used in the _script.js_ file and the _content.html_ file. It will hold the value set by the user in the Suricate application. |
| description       | true     | The description of the parameter. Describe the expected value. It will be display as an input label to the user. |
| type              | true     | The data type of the parameter. <br /> Here is the full list of available types to define in uppercase: <ul><li>**TEXT** - display a text input</li> <li>**SECRET** - display a password input</li> <li>**BOOLEAN** - display a check box</li> <li>**NUMBER** - display a number input</li> <li>**COMBO** - display a combo box</li> <li>**MULTIPLE** - display a combo box with check boxes</li> <li>**FILE** - display a file upload input</li></ul> |
| possibleValuesMap | false    | Contains the possible values of a combo box. This has to be set if the type of the parameter is **COMBO** or **MULTIPLE**. <br />  There are two information to set: <ul><li>**jsKey** - The key of the option, especially to use it in the _script.js_ file</li> <li>**value** - The related value displayed to the user in the Suricate application</li></ul>|
| defaultValue      | false    | The default value to set to the parameter. It will be displayed in the input by default in the Suricate application |
| usageExample      | false    | An example of how to fill the parameter |
| required          | true     | Define if the parameter is required or not |

## **Script.js**

_This file will make API requests and manage the process of your widget_

:warning: Informations
* This script is launched by the backend (not in the browser)
* Your script must define a function named **run** (This is the function executed by the backend)
* Your API calls must be done by invoking **Packages.call()** function
* In your script all data returned in the function run **must be in JSON**
* Two variables are injected in the script
    * **SURI_PREVIOUS** - it contains the previous data stored by the last widget execution
    * **SURI_INSTANCE_ID** - it contains the id of the widget instance

```javascript
//Example of Javascript file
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

## **Style.css**

_This file used to display the widget style._

:warning: Informations
* It's a pure CSS style file.
* All widget syle must be prefixed by **".widget.< technicalname >"** (The technical name is defined in the _description.yml_ file of the widget)

```CSS
/* Example of a Widget CSS file */

.widget.gituser {
    background-color:#47bbb3;
}
.widget.gituser .title {
    color: rgba(255, 255, 255, 0.7);
}
.widget.gituser .value {
    color: #fff;
}
.widget.gituser .change-rate i {
    margin-right:4px;
}
```

