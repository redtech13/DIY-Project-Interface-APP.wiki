# Inhalt

[TOC]

# Modules by Category

## Display
Modules that display information

| Type Id | Type               | Description                           |
| ------- | ------------------ | ------------------------------------- |
| 1       | Simple Text        | Shows simple string                   |
| 2       | Simple Number      | Shows simple number, may contain unit |
| 3       | Slider             | Shows slider                          |
| 4       | Title              | Shows big Text Broadcast              |
| 5       | ModuleToggleButton | Shows Button that can be toggled      |
***
## Edit
Modules that display information and change that information

| Type Id | Type               | Description                           |
| ------- | ------------------ | ------------------------------------- |
| 1       | Simple Text        | Shows simple string                   |
| 2       | Simple Number      | Shows simple number, may contain unit |
| 3       | Slider             | Shows slider                          |
| 5       | ModuleToggleButton | Shows Button that can be toggled      |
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

| ArrayList\<String> | Name   | Contains module-specific parameters                          |
| ------------------ | ------ | ------------------------------------------------------------ |
| int                | TypID  | The ID of the module, which distinguishes modules<br />Here always 1 |
| int                | Width  | pxWidth of the module                                        |
| int                | Height | pxHeight of the module                                       |
| String             | Name   | Module name                                                  |
| (optional)         |        |                                                              |
| String             | Text   | Text to be displayed in the module                           |


#### ModuleNumber

**_Param:**

| ArrayList\<String> | Name   | Contains module-specific parameters                          |
| ------------------ | ------ | ------------------------------------------------------------ |
| int                | TypID  | The ID of the module, which distinguishes modules<br />Here always 2 |
| int                | Width  | pxWidth of the module                                        |
| int                | Height | pxHeight of the module                                       |
| String             | Name   | Module name                                                  |
| String             | Unit   | Unit to be displayed under the number                        |
| (optional)         |        |                                                              |
| int                | Number | Number to be displayed in the module                         |

#### ModuleSlider

**_Param:**

| ArrayList\<String> | Name        | Contains module-specific parameters                          |
| ------------------ | ----------- | ------------------------------------------------------------ |
| int                | TypID       | The ID of the module, which distinguishes modules<br />Here always 3 |
| int                | Width  | pxWidth of the module                                        |
| int                | Height | pxHeight of the module                                       |
| String             | Name        | Module name                                                  |
| (optional)         |             |                                                              |
| int                | SliderValue | Value of the slider at initialization                        |

---

#### ModuleTitle

**_Param:**

| ArrayList\<String> | Name  | Contains module-specific parameters                          |
| ------------------ | ----- | ------------------------------------------------------------ |
| int                | TypID | The ID of the module, which distinguishes modules<br />Here always 4 |
| int                | Width  | pxWidth of the module                                        |
| int                | Height | pxHeight of the module                                       |
| String             | Name  | Module name                                                  |
| (optional)         |       |                                                              |
| String             | Title | Title to be displayed large in the module                    |

#### ModuleToggleButton

**_Param:**

| ArrayList\<String>     | Name   | Contains module-specific parameters                          |
| ---------------------- | ------ | ------------------------------------------------------------ |
| int                    | TypID  | The ID of the module, which distinguishes modules<br />Here always 5 |
| int                    | Width  | pxWidth of the module                                        |
| int                    | Height | pxHeight of the module                                       |
| String                 | Name   | Module name                                                  |
| (optional)             |        |                                                              |
| Bool (1=True, 0=False) | Active | State of the ToggleButton (initial state is false)           |

# Update process of the modules

When `Module.updateInformation(ArrayList<String> receivedStrings)` is called following parameters can be passed, leave null if not given:

#### ModuleText

**_Param:**

| ArrayList\<String> | Name | Contains module-specific parameters |
| ------------------ | ---- | ----------------------------------- |
| String             | Text | Text to be displayed in the module  |

#### ModuleNumber

**_Param:**

| ArrayList\<String> | Name   | Contains module-specific parameters  |
| ------------------ | ------ | ------------------------------------ |
| int                | Number | Number to be displayed in the module |

#### ModuleSlider

**_Param:**

| ArrayList\<String> | Name        | Contains module-specific parameters   |
| ------------------ | ----------- | ------------------------------------- |
| int                | SliderValue | Value of the slider at initialization |

#### ModuleTitle

**_Param:**

| ArrayList\<String> | Name  | Contains module-specific parameters       |
| ------------------ | ----- | ----------------------------------------- |
| String             | Title | Title to be displayed large in the module |

#### ModuleToggleButton

**_Param:**

| ArrayList\<String>     | Name   | Contains module-specific parameters |
| ---------------------- | ------ | ----------------------------------- |
| Bool (1=True, 0=False) | Active | State of the ToggleButton           |

# Checking updates of the modules

When `Module.getInformation()` is called an`ArrayList<String>` is returned in the same order of **"Update process of the modules"**.

