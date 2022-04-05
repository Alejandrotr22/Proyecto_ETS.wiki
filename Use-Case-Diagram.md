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

| Caso de Uso Cu |        **Remove User**           |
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

| Use Cases Cu |        **Create Dices Sets**           |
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

| Use Cases Cu |        **Remove Dices Sets**           |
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

| Use Cases Cu |        **Choose Dices Sets**           |
|----------------|-------------------------------------|
|Sources| |
|Actor|Player|
|Description|The player choose a Dice set|
|Basic Flow|The choose user can use his owns dices sets|
|Pre-conditions|Choose User|
|Post-conditions|None|
|Traceable requirements||
|Notes|A dice set is needed for a role-playing game|


#### 3.2.7 Elegir rol

| Caso de Uso Cu |        **Elegir Rol**           |
|----------------|-------------------------------------|
|Fuentes| |
|Actor|Jugador|
|Descripción|El jugador elige un rol.|
|Flujo básico|El jugador elige un rol para acceder a sus sets de dados predeterminados o consultar la información o fichas.|
|Pre-condiciones|Elegir usuario|
|Post-condiciones|Ninguna.|
|Requerimientos trazados|Roles creados previamente.|
|Notas||

#### 3.2.8 Lanzar Dado

| Caso de Uso Cu |        **Lanzar dado**           |
|----------------|-------------------------------------|
|Fuentes| |
|Actor|Jugador|
|Descripción|El jugador lanza un dado.|
|Flujo básico|El jugador lanza un dado del set de dados elegido, dando un valor aleatorio.|
|Pre-condiciones|Elegir set de dados o elegir rol.|
|Post-condiciones|Ninguna.|
|Requerimientos trazados|Haber dados que lanzar.|
|Notas|Los dados dan valores aleatorios puestos cuando se crean y no solo pueden dar números.|

#### 3.2.9 Crear Dado

| Caso de Uso Cu |        **Crear dado**           |
|----------------|-------------------------------------|
|Fuentes| |
|Actor|Jugador|
|Descripción|El jugador crea un dado con ciertos parámetros.|
|Flujo básico|El jugador crea un dado con el número de caras y el valor de esas caras para poder guardarlo en el set de dados.|
|Pre-condiciones|Elegir set de dados o elegir rol.|
|Post-condiciones|Ninguna.|
|Requerimientos trazados||
|Notas||

#### 3.2.10 Eliminar Dado

| Caso de Uso Cu |        **Eliminar dado**           |
|----------------|-------------------------------------|
|Fuentes| |
|Actor|Jugador|
|Descripción|El jugador elimina un dado de un set de dados.|
|Flujo básico|El jugador elimina un dado del set de dados elegido.|
|Pre-condiciones|Elegir set de dados o elegir rol.|
|Post-condiciones|Ninguna.|
|Requerimientos trazados|Haber roles creados previamente.|
|Notas||

#### 3.2.11 Consultar manual

| Caso de Uso Cu |        **Consultar manual**           |
|----------------|-------------------------------------|
|Fuentes| |
|Actor|Jugador|
|Descripción|El jugador consulta los manuales o fichas importantes del rol seleccionado.|
|Flujo básico|El jugador  tras elegir el rol que desea jugar consulta los manuales o fichas importantes del rol.|
|Pre-condiciones|Elegir set de dados o elegir rol.|
|Post-condiciones|Ninguna.|
|Requerimientos trazados|Haber roles creados previamente.|
|Notas||