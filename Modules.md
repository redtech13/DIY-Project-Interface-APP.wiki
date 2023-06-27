# Inhalt

[TOC]

# Modules by Category

## Display
Modules that display information

| Type Id | Type          | Description                           |
| ------- | ------------- | ------------------------------------- |
| 1       | Simple Text   | Shows simple string                   |
| 2       | Simple Number | Shows simple number, may contain unit |
| 3       | Slider        | Shows slider                          |
| 4       | Title         | Shows big Text Broadcast              |
***
## Edit
Modules that display information and change that information

| Type Id | Type          | Description                           |
| ------- | ------------- | ------------------------------------- |
| 1       | Simple Text   | Shows simple string                   |
| 2       | Simple Number | Shows simple number, may contain unit |
| 3       | Slider        | Shows slider                          |
***
## Control
Modules that only change information


***
## Data
Modules that send additional information



***

# Initialisisation of Modules

The modules are initialized via the function call of a Modules instance

```java
Modules.getModule(ArrayList<String> _Param, Point _Position)
```

**Parameter:**

| Type               | Name      | Description                         |
| ------------------ | --------- | ----------------------------------- |
| ArrayList\<String> | _Param    | Contains module-specific parameters |
| Point              | _Position | Position of the module in the GUI   |

Now the different parameters for the respective modules:

#### ModuleText

**_Param:**

| ArrayList\<String> | Name  | Contains module-specific parameters                          |
| ------------------ | ----- | ------------------------------------------------------------ |
| int                | TypID | The ID of the module, which distinguishes modules<br />Here always 1 |
| (optional)         |       |                                                              |
| String             | Text  | Text to be displayed in the module                           |
| String             | Name  | Module name                                                  |

#### ModuleNumber

**_Param:**

| ArrayList\<String> | Name   | Contains module-specific parameters                          |
| ------------------ | ------ | ------------------------------------------------------------ |
| int                | TypID  | The ID of the module, which distinguishes modules<br />Here always 2 |
| (optional)         |        |                                                              |
| int                | Number | Number to be displayed in the module                         |
| String             | Unit   | Unit to be displayed under the number                        |
| String             | Name   | Module name                                                  |

#### ModuleSlider

**_Param:**

| ArrayList\<String> | Name        | Contains module-specific parameters                          |
| ------------------ | ----------- | ------------------------------------------------------------ |
| int                | TypID       | The ID of the module, which distinguishes modules<br />Here always 3 |
| (optional)         |             |                                                              |
| int                | SliderValue | Value of the slider at initialization                        |
| String             | Name        | Module name                                                  |

---

#### ModuleTitle

**_Param:**

| ArrayList\<String> | Name  | Contains module-specific parameters                          |
| ------------------ | ----- | ------------------------------------------------------------ |
| int                | TypID | The ID of the module, which distinguishes modules<br />Here always 4 |
| (optional)         |       |                                                              |
| String             | Title | Title to be displayed large in the module                    |
| String             | Name  | Module name                                                  |

# Update process of the modules

When `Module.updateInformation(ArrayList<String> receivedStrings)` is called following parameters can be passed, leave null if not given:

#### ModuleText

**_Param:**

| ArrayList\<String> | Name | Contains module-specific parameters |
| ------------------ | ---- | ----------------------------------- |
| String             | Text | Text to be displayed in the module  |
| String             | Name | Module name                         |

#### ModuleNumber

**_Param:**

| ArrayList\<String> | Name   | Contains module-specific parameters   |
| ------------------ | ------ | ------------------------------------- |
| int                | Number | Number to be displayed in the module  |
| String             | Unit   | Unit to be displayed under the number |
| String             | Name   | Module name                           |

#### ModuleSlider

**_Param:**

| ArrayList\<String> | Name        | Contains module-specific parameters   |
| ------------------ | ----------- | ------------------------------------- |
| int                | SliderValue | Value of the slider at initialization |
| String             | Name        | Module name                           |

---

#### ModuleTitle

**_Param:**

| ArrayList\<String> | Name  | Contains module-specific parameters       |
| ------------------ | ----- | ----------------------------------------- |
| String             | Title | Title to be displayed large in the module |
| String             | Name  | Module name                               |

# Checking updates of the modules

When `Module.getInformation()` is called an`ArrayList<String>` is returned in the same order of **"Update process of the modules"**.

