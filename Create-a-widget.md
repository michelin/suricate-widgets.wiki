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

Note: The variable **SURI_INSTANCE_ID** is available. This a unique ID that identifies the widget instanciation on a dashboard. So, if you need to select the widget to use it in JavaScript or CSS, you can use the class selector **.widget-{{SURI_INSTANCE_ID}}**.

As in the example above, it is possible to add custom JavaScript or calls to JavaScript libraries to improve the widget display.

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
| libraries     | false    | A list that contains the names of all the external JavaScript libraries that are required by the widget. <br /> The libraries have to be manually imported as minified files into _libraries_ folder at the root of the widget repository. <br /> At the execution, the libraries will be injected in the DOM so they are available for the widget. |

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
    name: 'SURI_JQL_ALL'
    description: 'Jira JQL query to count all issues'
    type: TEXT
    usageExample: 'fixVersion = "XXX 1.1" AND project = XXXX'
    required: true
  -
    name: 'SURI_JQL_CLOSED'
    description: 'Jira JQL query to count all closed issues'
    type: TEXT
    usageExample: 'fixVersion = "XXX 1.1" AND project = XXXX and status in (Closed, Done, "Done Done")'
    required: true
  -
    name: 'SURI_DISPLAY_COUNT'
    description: 'Display amount of data on the widget'
    type: BOOLEAN
    defaultValue: false
    required: false
```

Here is the full list of available parameters for the _params.yml_ file:

| Param             | Required | Description |
| ----------------- | -------- | ----------- |
| name              | true     | The name of the variable. It has to start with the keyword "_SURI__". Then the variable can be used in the _script.js_ file and the _content.html_ file. It will hold the value set by the user in the Suricate application. |
| description       | true     | The description of the parameter. Describe the expected value. It will be display as an input label to the user. |
| type              | true     | The data type of the parameter. <br /> Here is the full list of available types to define in uppercase: <ul><li>**TEXT** - display a text input</li> <li>**PASSWORD** - display a password input</li> <li>**BOOLEAN** - display a check box</li> <li>**NUMBER** - display a number input</li> <li>**COMBO** - display a combo box</li> <li>**MULTIPLE** - display a combo box with check boxes</li> <li>**FILE** - display a file upload input</li></ul> |
| possibleValuesMap | false    | Contains the possible values of a combo box. This has to be set if the type of the parameter is **COMBO** or **MULTIPLE**. <br /> There are two information to set: <ul><li>**jsKey** - The key of the option, especially to use it in the _script.js_ file</li> <li>**value** - The related value displayed to the user in the Suricate application</li></ul>|
| defaultValue      | false    | The default value to set to the parameter. It will be displayed in the input by default in the Suricate application |
| usageExample      | false    | An example of how to fill the parameter |
| required          | true     | Define if the parameter is required or not |

## 📜 **Script.js**

This file is the core of the widget. It contains the business process of the widget and defines what the widget do. Most of the time, it will submit requests to REST APIs and process the retrieved data to send to the Front-End.

How does the script work ?
* It is executed by the Spring Boot Back-End with [Nashorn](https://en.wikipedia.org/wiki/Nashorn_(JavaScript_engine)).
* It has to define a function named _run_. This is the function executed by the Back-End. All the data returned by the _run_ function have to be stringified in a JSON format.
* The calls to the REST APIs have to be done by invoking **Packages.get()** or **Packages.post()**. It will invoke one of [the _get_ or _post_ methods](https://github.com/suricate-io/suricate/blob/dev/src/main/java/io/suricate/monitoring/services/nashorn/script/NashornWidgetScript.java) defined in Java according to the given parameters, and submit the request to the REST API with the _okhttp_ library. 

    * The _get_ method accepts these parameters:
        * **url** - the URL of the endpoint to call.
        * **headerName** - the name of a header to add. Can be used for example to add an _Authorization_ header.
        * **headerValue** - the value to set to the added header.
        * **headerToReturn** - the name of the header that we want the value to be returned.

    * The _post_ method accepts these parameters:
        * **url** - the URL of the endpoint to call.
        * **body** - the body of the request. 
        * **headerName** - the name of a header to add. Can be used for example to add an _Authorization_ header.
        * **headerValue** - the value to set to the added header.
        * **mediaType** - the required media type of the response.

* Two variables are injected in the script and can be used:
    * **SURI_PREVIOUS** - contains the previous data computed by the last execution of the widget
    * **SURI_INSTANCE_ID** - contains the ID of the widget instance

```javascript
function run (){
    var data = {};
    var jsonResponseAll = Packages.call(WIDGET_CONFIG_JIRA_URL + "/jra/rest/api/2/search?jql="+encodeURIComponent(SURI_JQL_ALL)+"&maxResults=0", "Authorization", "Basic "+Packages.btoa(WIDGET_CONFIG_JIRA_USER+":"+WIDGET_CONFIG_JIRA_PASSWORD), null);
    if (jsonResponseAll == null) {
        return null;
    }
    var jsonResponseClosed = Packages.call(WIDGET_CONFIG_JIRA_URL + "/jra/rest/api/2/search?jql="+encodeURIComponent(SURI_JQL_CLOSED)+"&maxResults=0", "Authorization", "Basic "+Packages.btoa(WIDGET_CONFIG_JIRA_USER+":"+WIDGET_CONFIG_JIRA_PASSWORD), null);
    if (jsonResponseClosed == null) {
        return null;
    }

    var jsonObjectClosed = JSON.parse(jsonResponseClosed);
    var jsonObjectAll = JSON.parse(jsonResponseAll);
    var value = (jsonObjectClosed.total * 100) / jsonObjectAll.total;

    data.valueCountSelect = jsonObjectClosed.total;
    data.valueCountAll = jsonObjectAll.total;
    data.value = isNaN(value) ? 0 : value.toFixed(0);
    data.displayCount = !(typeof SURI_DISPLAY_COUNT === 'undefined' || SURI_DISPLAY_COUNT === "false");

    return JSON.stringify(data);
}
```

## 📄 **Style.css**

This file is used to add CSS style to the widget.

Usage information:
* It is a pure CSS style file.
* All the classes have to be prefixed by `.widget.<technicalname>`. The technical name is the one defined in the _description.yml_ file of the widget.

```CSS
.widget.jirameter {
    background-color: #9c4274;
}
.widget.jirameter input.meter {
    background-color: #662b4c;
    color: #fff;
}
.widget.jirameter .nbJira {
    color: rgba(255, 255, 255, 0.7);
    font-size: 16px;
    padding: 5px 0 5px 0;
}
.widget.jirameter .title {
    color: rgba(255, 255, 255, 0.7);
}
```

