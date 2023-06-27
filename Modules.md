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

# Modules by Type Id

## ModuleText

**Parameter:**

| Typ               | Name      | Beschreibung                       |
| ----------------- | --------- | ---------------------------------- |
| ArrayList<String> | _Param    | Enthält modulspezifische Parameter |
| Point             | _Position | Position des Moduls im GUI         |

**_Param:**

| ArrayList<String> | _Param | Enthält modulspezifische Parameter                           |
| ----------------- | ------ | ------------------------------------------------------------ |
| int               | TypID  | Die ID des Moduls, welche Module unterscheidet<br />Hier immer 1 |
| String            | Name   | Name des Moduls                                              |
| String            | Text   | Text der im Modul angezeigt werden soll                      |

## ModuleNumber

**Parameter:**

| Typ               | Name      | Beschreibung                       |
| ----------------- | --------- | ---------------------------------- |
| ArrayList<String> | _Param    | Enthält modulspezifische Parameter |
| Point             | _Position | Position des Moduls im GUI         |

**_Param:**

| ArrayList<String> | _Param | Enthält modulspezifische Parameter                           |
| ----------------- | ------ | ------------------------------------------------------------ |
| int               | TypID  | Die ID des Moduls, welche Module unterscheidet<br />Hier immer 2 |
| String            | Name   | Name des Moduls                                              |
| String            | Unit   | Einheit die unter der Zahl angezeigt werden soll             |
| int               | Number | Zahl die im Modul angezeigt werden soll                      |

## ModuleSlider

**Parameter:**

| Typ               | Name      | Beschreibung                       |
| ----------------- | --------- | ---------------------------------- |
| ArrayList<String> | _Param    | Enthält modulspezifische Parameter |
| Point             | _Position | Position des Moduls im GUI         |

**_Param:**

| ArrayList<String> | _Param      | Enthält modulspezifische Parameter                           |
| ----------------- | ----------- | ------------------------------------------------------------ |
| int               | TypID       | Die ID des Moduls, welche Module unterscheidet<br />Hier immer 3 |
| String            | Name        | Name des Moduls                                              |
| int               | SliderValue | Wert des Sliders bei Initialisierung                         |

---

## ModuleTitle

**Parameter:**

| Typ               | Name      | Beschreibung                       |
| ----------------- | --------- | ---------------------------------- |
| ArrayList<String> | _Param    | Enthält modulspezifische Parameter |
| Point             | _Position | Position des Moduls im GUI         |

**_Param:**

| ArrayList<String> | _Param | Enthält modulspezifische Parameter                           |
| ----------------- | ------ | ------------------------------------------------------------ |
| int               | TypID  | Die ID des Moduls, welche Module unterscheidet<br />Hier immer 4 |
| String            | Name   | Name des Moduls                                              |
| String            | Title  | Titel der im Modul groß angezeigt werden soll                |

