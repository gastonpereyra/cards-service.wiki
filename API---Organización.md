# 📞  API
## 👥 Organización

![Profile Cards Banner](https://user-images.githubusercontent.com/39351850/133937678-28adceb4-db43-419e-8e3f-cd087b1209bf.png)

---

✔️ Estas APIs estan centradas en la info para **Organizaciones de Github** :octocat: 

⚠️ NO funcionan con Usuarios o equipos.

---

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
