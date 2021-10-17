# 📞  API
## 👤 Usuario

![Profile Cards Banner](https://user-images.githubusercontent.com/39351850/133937678-28adceb4-db43-419e-8e3f-cd087b1209bf.png)

---

✔️ Estas APIs estan centradas en la info Usuarios de Github :octocat: 

⚠️ NO funcionan con Organizaciones o equipos.

---

### 📈 Stats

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
* `hideBorders`: _true | false_
  * Por default `false`
* `hideYear`: _true | false_
* `hide` : _string_ 
  * el nombre de los datos a ocultar separado por comas.
  * Ejemplo `hide=prs,commits`

* `showIcons`: _true | false_
* `includeAlCommits`: _true | false_

> 🖌️ **Colores**

* `theme` : _dark | light | error_
* `iconColor` : _string_
* `titleColor` : _string_
* `textColor` : _string_
* `backgroundColor` : _string_

Todos los Colores son en HEX. En caso de no pasar uno se usará el del `theme` elegido, y sino el default que es `dark`.

</details>

#### ⏺️ Ejemplo

`https://rgp-cards-service.vercel.app/api/user/gastonpereyra?theme=dark&width=400`

![imagen](https://user-images.githubusercontent.com/39351850/137608185-882b5406-5fc3-4f67-9202-4bc4a87043b3.png)

--- 

### 🔝 Ranking de Lenguajes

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
* `hideBorders`: _true | false_

> 🖌️ **Colores**

* `theme` : _dark | light | error_
* `iconColor` : _string_
* `titleColor` : _string_
* `textColor` : _string_
* `backgroundColor` : _string_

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

> 🖌️ **Colores**

* `theme` : _dark | light | error_
* `iconColor` : _string_
* `titleColor` : _string_
* `textColor` : _string_
* `backgroundColor` : _string_

</details>

#### ⏺️ Ejemplo

`https://rgp-cards-service.vercel.app/api/user/gastonpereyra/repository/gastonpereyra`

![imagen](https://user-images.githubusercontent.com/39351850/137608451-775c09ec-e9eb-47c9-9714-0085c166d839.png)
