## 🚁 Overview

A widget **category** is a folder containing : 
* A "description.yml" file which describes the category
* A "icon.png" file to associate an icon to the category in Suricate
* A folder which contains all the widgets related to this category

For more information, check the [widgets repository architecture page](https://github.com/suricate-io/widgets/wiki/Widgets-repository-architecture).

## Description.yml

_This file describe the category and contains the associated variables_

```yml
# Example of the file
name: Jenkins
technicalName: jenkins
configurations:
  -
    key: 'WIDGET_CONFIG_JENKINS_USER'
    dataType: STRING
  -
    key: 'WIDGET_CONFIG_JENKINS_PASSWORD'
    dataType: PASSWORD
  -
    key: 'WIDGET_CONFIG_JENKINS_URL'
    dataType: STRING
```

You'll find below the full list of possible params in this file:

| Param          | Required | Description |
| -------------- | -------- | ----------- |
| name           | true     | The category name display to the user |
| technicalName  | true     | The name as the unique key in the backend to identify your widget |
| configurations | false    | Contains the list of needed configurations for the widgets of this category. <br /><br /> The elements of the list must declare the following variables: <ul><li>**key** - This is the variable used in the widget files (script.js and content.html). The key name **must start by WIDGET_CONFIG_** </li> <li>**dataType** - The type of this variable, you can use any of these types <ul><li>INTEGER</li> <li>STRING</li> <li>PASSWORD</li></ul> </li></ul>|

## Icon.png

_An image that represent this category_

## Widgets folder

_Folder that hold all the related widgets_

For more information on the widget creation take a look to our [related topic](https://github.com/suricate-io/widgets/wiki/How-to-create-a-Widget)