# 📞  API
## 👥 Organización

![Profile Cards Banner](https://user-images.githubusercontent.com/39351850/133937678-28adceb4-db43-419e-8e3f-cd087b1209bf.png)

---

✔️ Estas APIs estan centradas en la info para **Organizaciones de Github** :octocat: 

⚠️ NO funcionan con Usuarios o equipos.

---

### 📈 Stats

Muestra los stats de una Organización tiene en cuenta:

* Members
* Teams
* Projects
* Stars
* Packages
* Repositories

Tambien se muestra cuanto tiempo estuvo el usuario activo (en años). Y en conjunto a esto una barra de progreso. Cuando esta al 100% significa que el usuario se creo el primer día que se pusó online Github.

> Osea la Barra Progreso marca cuanto el usuario estuvo presente la vida de Github.

#### 🔗 URL
* `/api/organization/{username}`

<details>

#### 🆔 Path Paramenters
* `username`: _string_
  * Nombre de la organización

#### ❔ Query Parameters

> 📏 **Tamaños**

* `width` : _number_ 
  * Por default `460`
  * Ancho total de la Imagen

* `lineHeigth`: _number_ 
  * Por default `25`
  * Alto de cada linea de stat

> ✂️ **Datos a Mostrar**

* `hideTitle` : _true | false_
  * Por default `false`
  * Indica si se debe mostrar o no el Titulo de la Imagen
* `hideBorders`: _true | false_
  * Por default `false`
  * Inidica si se debe mostrar o no los bordes
* `hideYear`: _true | false_
  * Por default `false`
  * Indica si debe o no mostrar los años activo y la barra de progreso
* `hide` : _stars | members | teams | packages | projects | repositories_ 
  * Por default `[]`
  * Inidca los nombres de los datos a ocultar separado por comas.
  * Ejemplo `hide=packages,teams`

* `showIcons`: _true | false_
  * Por default `true`
  * Indica si se debe o no mostrar los iconos de los stats

> 🖌️ **Colores**

* `theme` : _dark | light | error_
* `iconColor` : _string_
* `titleColor` : _string_
* `textColor` : _string_
* `backgroundColor` : _string_

➕ [Para más INFO](https://github.com/gastonpereyra/cards-service/wiki/API---Base#-colores)

</details>

#### ⏺️ Ejemplo

`https://rgp-cards-service.vercel.app/api/organization/github`

![imagen](https://user-images.githubusercontent.com/39351850/137646524-e8266dec-8b52-448f-891e-71cfc1e79d75.png)

--- 

### 🔝 Ranking de Lenguajes

Se muestra una imagen con todos los lenguajes usados y en que porcentaje.

> ❗ Solo muestra los lengaujes de los repos propios, no tiene en cuenta el fork

Se muestran ordenado de mayor a menor. Los colores de cada lenguaje son los provistos por Github

#### 🔗 URL
* `/api/organization/{username}/languages`

<details>

#### 🆔 Path Paramenters
* `username`: _string_
  * Nombre de la organización

#### ❔ Query Parameters

> 📏 **Tamaños**

* `width` : _number_ 
  * Por default `300`
  * Ancho total de la Imagen

* `lineHeigth`: _number_ 
  * Por default `25`
  * Alto de cada linea de stat

> ✂️ **Datos a Mostrar**

* `hideTitle` : _true | false_
  * Por default `false`
  * Indica si se debe mostrar o no el Titulo de la Imagen
* `hideBorders`: _true | false_
  * Por default `false`
  * Indica si se debe mostrar o no el Titulo de la Imagen
* `hide` : _string_ 
  * Por default `[]`
  * Inidca los nombres de los lenguajes a ocultar separado por comas.
  * Ejemplo `hide=java,css`

* `isCompact`: _true | false_
  * Por default `false`
  * Indica si se muestra una versión compacta. La diferencia es que en la imagen habitual cada lenguaje se muestra por separado, y en la versión compacta se muestra en una barra de progreso conjunta

> 🖌️ **Colores**

* `theme` : _dark | light | error_
* `iconColor` : _string_
* `titleColor` : _string_
* `textColor` : _string_
* `backgroundColor` : _string_

➕ [Para más INFO](https://github.com/gastonpereyra/cards-service/wiki/API---Base#-colores)

</details>

#### ⏺️ Ejemplo

`https://rgp-cards-service.vercel.app/api/organization/github/languages?isCompact=true`

![imagen](https://user-images.githubusercontent.com/39351850/137647202-d777103a-3cb2-4b1a-84de-9a50a4d0e594.png)

### 📍 Repositorios

Esta imagen intenta simular los "pins", donde se muestran algunos datos de los repositorios. Originalmente estos "pins" se pueden poner hasta 6.

Con esta imagen se pueden poner todos los que uno quiera.

#### 🔗 URL
* `/api/organization/{username}/repository/{repositoryName}`

<details>

#### 🆔 Path Paramenters
* `username`: _string_
  * Nombre de la Organización
* `repositoryName`: _string_
  * Nombre del Repositorio

#### ❔ Query Parameters

> 📏 **Tamaños**

* `width` : _number_ 
  * Por default `400`
  * Ancho total de la Imagen

* `lineHeigth`: _number_ 
  * Por default `10`
  * Alto de cada linea de la descripción

> ✂️ **Datos a Mostrar**

* `hideTitle` : _true | false_
  * Por default `false`
* `hideBorders`: _true | false_
  * Por default `false`
* `showOwner`: _true | false_
  * Por default `true`

> 🖌️ **Colores**

* `theme` : _dark | light | error_
* `iconColor` : _string_
* `titleColor` : _string_
* `textColor` : _string_
* `backgroundColor` : _string_

➕ [Para más INFO](https://github.com/gastonpereyra/cards-service/wiki/API---Base#-colores)

</details>

#### ⏺️ Ejemplo

`https://rgp-cards-service.vercel.app/api/organization/github/repository/scientist`

![imagen](https://user-images.githubusercontent.com/39351850/137608686-00c22be8-f0b8-4b65-b15f-2fd0ee40d9f5.png)
