# 📞  API
## 👤 Usuario

![Profile Cards Banner](https://user-images.githubusercontent.com/39351850/133937678-28adceb4-db43-419e-8e3f-cd087b1209bf.png)

---

✔️ Estas APIs estan centradas en la info Usuarios de Github :octocat: 

⚠️ NO funcionan con Organizaciones o equipos.

---

### 📈 Stats

Muestra los stats de un Usuario en cuenta a:

* Commits
* Pull requests (PR)
* Issues
* Stars
* Contributions

Tambien se muestra cuanto tiempo estuvo el usuario activo (en años). Y en conjunto a esto una barra de progreso. Cuando esta al 100% significa que el usuario se creo el primer día que se pusó online Github.

> Osea la Barra Progreso marca cuanto el usuario estuvo presente la vida de Github.

#### 🔗 URL
* `/api/user/{username}`

<details>

#### 🆔 Path Paramenters
* `username`: _string_
  * Nombre del usuario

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
* `hide` : _stars | commits | issues | prs | contributions_ 
  * Por default `[]`
  * Inidca los nombres de los datos a ocultar separado por comas.
  * Ejemplo `hide=prs,commits`

* `showIcons`: _true | false_
  * Por default `true`
  * Indica si se debe o no mostrar los iconos de los stats
* `includeAlCommits`: _true | false_
  * Por default `true`
  * Indica si se muestran todos los commits o solo los del año actual

> 🖌️ **Colores**

* `theme` : _dark | light | error_
* `iconColor` : _string_
* `titleColor` : _string_
* `textColor` : _string_
* `backgroundColor` : _string_

➕ [Para más INFO](https://github.com/gastonpereyra/cards-service/wiki/API---Base#-colores)

</details>

#### ⏺️ Ejemplo

`https://rgp-cards-service.vercel.app/api/user/gastonpereyra?theme=dark&width=400`

![imagen](https://user-images.githubusercontent.com/39351850/137608185-882b5406-5fc3-4f67-9202-4bc4a87043b3.png)

--- 

### 🔝 Ranking de Lenguajes

Se muestra una imagen con todos los lenguajes usados y en que porcentaje.

> ❗ Solo muestra los lengaujes de los repos propios, no tiene en cuenta el fork

Se muestran ordenado de mayor a menor. Los colores de cada lenguaje son los provistos por Github

#### 🔗 URL
* `/api/user/{username}/languages`

<details>

#### 🆔 Path Paramenters
* `username`: _string_
  * Nombre del usuario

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

`https://rgp-cards-service.vercel.app/api/user/gastonpereyra/languages?theme=dark&width=400`

![imagen](https://user-images.githubusercontent.com/39351850/137608459-03625272-33dc-4231-a9aa-930c4c4ea02d.png)

`https://rgp-cards-service.vercel.app/api/user/gastonpereyra/languages?theme=dark&width=400&isCompact=true`

![imagen](https://user-images.githubusercontent.com/39351850/137608501-b2ebabba-ee1f-44d2-92ec-da8fe5ddc060.png)

---

### 📍 Repositorios

Esta imagen intenta simular los "pins", donde se muestran algunos datos de los repositorios. Originalmente estos "pins" se pueden poner hasta 6.

Con esta imagen se pueden poner todos los que uno quiera.

#### 🔗 URL
* `/api/user/{username}/repository/{repositoryName}`

<details>

#### 🆔 Path Paramenters
* `username`: _string_
  * Nombre del usuario
* `repositoryName`: _string_
  * Nombre del Repositorio

#### ❔ Query Parameters

> 📏 **Tamaños**

* `width` : _number_ 
  * Por default `420`
  * Ancho total de la Imagen

* `lineHeigth`: _number_ 
  * Por default `25`
  * Alto de cada linea de stat

> ✂️ **Datos a Mostrar**

* `hideTitle` : _true | false_
  * Por default `false`
* `hideBorders`: _true | false_
  * Por default `false`
* `showOwner`: _true | false_
  * Por default `true`
  * Indica si se debe mostrar o no el Dueño del Repositorio

> 🖌️ **Colores**

* `theme` : _dark | light | error_
* `iconColor` : _string_
* `titleColor` : _string_
* `textColor` : _string_
* `backgroundColor` : _string_

➕ [Para más INFO](https://github.com/gastonpereyra/cards-service/wiki/API---Base#-colores)

</details>

#### ⏺️ Ejemplo

`https://rgp-cards-service.vercel.app/api/user/gastonpereyra/repository/gastonpereyra`

![imagen](https://user-images.githubusercontent.com/39351850/137608451-775c09ec-e9eb-47c9-9714-0085c166d839.png)
