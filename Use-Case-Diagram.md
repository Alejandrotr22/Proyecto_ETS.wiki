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
|References|Create dices set,Choose a Role,Manuals ckecks, roll dices, Create dices, remove Dices, Create Users, Remove Users|
|Notes||
|Authors|Alejandro Toste y Oliver Perez|
|Date|09/03/22|

### 3.2 Use Case Specifications

#### 3.2.1 Choose User

| Use Case Cu |        **Choose User**           |
|----------------|-------------------------------------|
|Fuentes| |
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
|Souces| |
|Actor|Player|
|Description|The player choose a user|
|Basic Flow|The player choose a user to access the roles and their dices sets. |
|Pre-conditions|None|
|Post-conditions|None|
|Traceable requirements||
|Notes|A user have dices sets and roles that they have chosen.|

#### 3.2.3 Eliminar usuario

| Caso de Uso Cu |        **Eliminar Usuario**           |
|----------------|-------------------------------------|
|Fuentes| |
|Actor|Jugador|
|Descripción|El jugador elimina un usuario.|
|Flujo básico|El jugador elimina un usuario y toda su información contenida.|
|Pre-condiciones|Ninguna.|
|Post-condiciones|Ninguna.|
|Requerimientos trazados|Usuarios existentes.|
|Notas||

#### 3.2.4 Crear Set de Dados

| Caso de Uso Cu |        **Crear Set de Dados**           |
|----------------|-------------------------------------|
|Fuentes| |
|Actor|Jugador|
|Descripción|El jugador crea un set de dados que almacenan una cierta cantidad de dados.|
|Flujo básico|El jugador elegido, puede crear un set de dados propios con el fin de guardar sus dados creados.|
|Pre-condiciones|Elegir usuario|
|Post-condiciones|Ninguna.|
|Requerimientos trazados||
|Notas|Un set de dados es un conjunto de estos necesarios para un juego de rol.|

#### 3.2.5 Eliminar Set de Dados

| Caso de Uso Cu |        **Eliminar Set de Dados**           |
|----------------|-------------------------------------|
|Fuentes| |
|Actor|Jugador|
|Descripción|El jugador elimina un set de dados eliminando así sus dados.|
|Flujo básico|El jugador elegido, elimina un set de dados propios para borrar los dados creados.|
|Pre-condiciones|Elegir usuario|
|Post-condiciones|Ninguna.|
|Requerimientos trazados||
|Notas|Un set de dados es un conjunto de estos necesarios para un juego de rol.|


#### 3.2.6 Elegir Set de Dados

| Caso de Uso Cu |        **Elegir Set de Dados**           |
|----------------|-------------------------------------|
|Fuentes| |
|Actor|Jugador|
|Descripción|El jugador elige un set de dados|
|Flujo básico|El jugador elegido, para poder utilizar los dados creados.|
|Pre-condiciones|Elegir usuario|
|Post-condiciones|Ninguna.|
|Requerimientos trazados||
|Notas|Un set de dados es un conjunto de estos necesarios para un juego de rol.|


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