## 🚁 Overview

A widget **category** is a folder containing: 
* A "description.yml" file which describes the category
* A "icon.png" file to associate an icon to the category in Suricate
* A folder which contains all the widgets related to this category

For more information, check the [widgets repository architecture page](https://github.com/suricate-io/widgets/wiki/Widgets-repository-architecture).

## 📄 Description.yml

This file describes the category and contains the associated parameters.

```yml
name: Jenkins
technicalName: jenkins
configurations:
  -
    key: 'WIDGET_CONFIG_JENKINS_USER'
    dataType: TEXT
  -
    key: 'WIDGET_CONFIG_JENKINS_PASSWORD'
    dataType: PASSWORD
  -
    key: 'WIDGET_CONFIG_JENKINS_URL'
    dataType: TEXT
```

You'll find below the full list of possible parameters to set in this file:

| Param          | Required | Description |
| -------------- | -------- | ----------- |
| name           | true     | The name of the category to display in Suricate. |
| technicalName  | true     | The primary key of the widget. Used by the Back-End to uniquely identify a widget. |
| configurations | false    | Some parameters associated with the category. All the widgets of the category will share these parameters. The values have to be defined directly from the _Configuration_ tab in the Suricate application. <br/><br/> The parameters must declare the following properties: <ul><li>**key** - _The name of the parameter used by the widget. It must start by WIDGET_CONFIG._</li> <li>**dataType** - _The type of the parameter. It must be one of these types (NUMBER, TEXT, PASSWORD)._|

## ♐ Icon.png

An icon to be associated with the category. The icon will be displayed in the Suricate application.

## Widgets folder

_Folder that hold all the related widgets_

For more information on the widget creation take a look to our [related topic](https://github.com/suricate-io/widgets/wiki/How-to-create-a-Widget)