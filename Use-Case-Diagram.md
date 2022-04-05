## 1.Introduction

RolADice is a young project for role players, was created to use or create virtual dices or consult the manuals of the role you want to play.

## 2.Use Case Diagram

<div align="center">
<img width="60%" src="https://github.com/Alejandrotr22/Proyecto_ETS/blob/main/diagramas/diagrama%20de%20casos%20de%20uso/RolADice%20CU.png?raw=true">
</div>

## 3.Use Case Specifications

### 3.1 Actors Specifications

#### 3.1.1 Player


| Actors |        **Player**           |
|-------|------------------------------|
|Description|A role player wants to be able to roll virtual dices and consult manuals. |
|Features|None|
|Relations|No relations with other actor.|
|References|Create dices sets,Choose a Role,Manuals checks, roll dices, Create dices, Remove Dices, Create Users, Remove Users|
|Notes||
|Authors|Alejandro Toste y Oliver Perez|
|Date|09/03/22|

### 3.2 Use Case Specifications

#### 3.2.1 Choose User

| Use Case Cu |        **Choose User**           |
|----------------|-------------------------------------|
|Sources| |
|Actor|Player|
|Description|The player can create dices sets that stores a number of dices.|
|Basic Flow|The choose player can create dices sets and next save his created dices.|
|Pre-conditions|Choose User|
|Post-conditions|None|
|Traceable requirements|Existing user|
|Notes||

#### 3.2.2 Create User

| Use Case Cu |        **Create User**           |
|----------------|-------------------------------------|
|Sources| |
|Actor|Player|
|Description|The player choose a user|
|Basic Flow|The player choose a user to access the roles and their dices sets. |
|Pre-conditions|None|
|Post-conditions|None|
|Traceable requirements||
|Notes|A user have dices sets and roles that they have chosen.|

#### 3.2.3 Remove User

| Use Case Cu |        **Remove User**           |
|----------------|-------------------------------------|
|Sources| |
|Actor|Player|
|Description|The player remove a user|
|Basic Flow|The player remove a user and all the information|
|Pre-conditions|None|
|Post-conditions|None|
|Traceable requirements|Existing Users|
|Notes||

#### 3.2.4 Create Dice set

| Use Case Cu |        **Create Dices Sets**           |
|----------------|-------------------------------------|
|Sources| |
|Actor|Player|
|Description|The player creates a dice set that stores a certain numer of dices|
|Basic Flow|The choose user can create his owns dices sets and save then|
|Pre-conditions|Choose User|
|Post-conditions|None|
|Traceable requirements||
|Notes|A dice set is needed for a role-playing game|

#### 3.2.5 Remove Dice Set

| Use Case Cu |        **Remove Dices Sets**           |
|----------------|-------------------------------------|
|Sources| |
|Actor|Player|
|Description|The player remove a Dice set,removing all dices|
|Basic Flow|The choose user can remove his owns dices sets|
|Pre-condiciones|Choose User|
|Post-condiciones|None|
|Traceable requirements||
|Notes|A dice set is needed for a role-playing game|


#### 3.2.6 Choose Dices Set

| Use Case Cu |        **Choose Dices Sets**           |
|----------------|-------------------------------------|
|Sources| |
|Actor|Player|
|Description|The player choose a Dice set|
|Basic Flow|The choose user can use his owns dices sets|
|Pre-conditions|Choose User|
|Post-conditions|None|
|Traceable requirements||
|Notes|A dice set is needed for a role-playing game|


#### 3.2.7 Choose role

| Use Case Cu |        **Choose role**           |
|----------------|-------------------------------------|
|Sources| |
|Actor|Player|
|Description|The player choose a Role|
|Basic Flow|The user  choose a role for access his own default dices sets or check the information and the tokens|
|Pre-conditions|Choose User|
|Post-conditions|None|
|Traceable requirements|Pre-created roles|
|Notes||

#### 3.2.8 Roll Dice

| Use Case Cu |        **Roll Dice**           |
|----------------|-------------------------------------|
|Sources| |
|Actor|Player|
|Description|The player roll a dice|
|Basic Flow|The player rolls one die from the chosen dice set, giving a random value|
|Pre-conditions|Choose Dice set or choose a role|
|Post-conditions|None|
|Traceable requirements|Have dice to roll|
|Notes|Dice show random values ​​when are created and can't just give numbers|

#### 3.2.9 Create Dice

| Use Case Cu |        **Create Dice**           |
|----------------|-------------------------------------|
|Sources| |
|Actor|Player|
|Description|The player create a dice with hundreds of parameters|
|Basic Flow|The player creates a dice with the number of faces and the value of those faces in order to store it in the dice set|
|Pre-conditions|Choose Dice set or choose a role|
|Post-conditions|None|
|Traceable requirements||
|Notes||

#### 3.2.10 Remove Dice

| Use Case Cu |        **Remove Dice**           |
|----------------|-------------------------------------|
|Sources| |
|Actor|Player|
|Description|The player remove a dice of a dice set|
|Basic Flow|The player remove a dice of the choosed set|
|Pre-conditions|Choose Dice set or choose a role|
|Post-conditions|None|
|Traceable requirements|Pre-create a role|
|Notes||

#### 3.2.11 Consult Manual

| Use Case Cu |        **Consult Manual**           |
|----------------|-------------------------------------|
|Sources| |
|Actor|Player|
|Description|The player consults the important manuals or files of the selected role|
|Basic Flow|The player, after choosing the role, consults the important manuals or files of the role|
|Pre-conditions|Choose Dice set or choose a role|
|Post-conditions|None|
|Traceable requirements|Pre-create a role|
|Notes||