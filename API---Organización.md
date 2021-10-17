# 📞  API
## 👥 Organización

![Profile Cards Banner](https://user-images.githubusercontent.com/39351850/133937678-28adceb4-db43-419e-8e3f-cd087b1209bf.png)

---

✔️ Estas APIs estan centradas en la info para Organizaciones de Github :octocat: 

⚠️ NO funcionan con Usuarios o equipos.

---

### 📍 Repositorios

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
  * Por default `420`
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

`https://rgp-cards-service.vercel.app/api/organization/github/repository/scientist`

![imagen](https://user-images.githubusercontent.com/39351850/137608686-00c22be8-f0b8-4b65-b15f-2fd0ee40d9f5.png)
