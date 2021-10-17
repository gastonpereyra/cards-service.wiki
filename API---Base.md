# 📞 API
## ℹ️ Base - Conceptos Generales

![Profile Cards Banner](https://user-images.githubusercontent.com/39351850/133937678-28adceb4-db43-419e-8e3f-cd087b1209bf.png)

---

### 🎨 Colores

Existen 4 campos especificos para customizar los colores:

* `iconColor`
* `titleColor`
* `textColor`
* `backgroundColor`

Todos los Colores son en HEX. 

Existe otro campo:

* `theme`

Este campo son valores pre-setteados, existen solo 3 y todos intentan emular temas nativos de Github.

#### 🌑 Tema - Dark

* valor: `dark`

> 🖌️ Colores

* `iconColor`: `#6cc644`
* `titleColor`: `#217aff`
* `textColor`: `#c9d1d9`
* `backgroundColor`: `#0d1117`

#### 🌤️ Tema - Light

* valor: `light`

> 🖌️ Colores

* `iconColor`: `#6cc644`
* `titleColor`: `#217aff`
* `textColor`: `#0d1117`
* `backgroundColor`: `#ffffff`

#### 🔴 Tema - Error

* valor: `error`

> 🖌️ Colores

* `iconColor`: `#FFC220`
* `titleColor`: `#FFC220`
* `textColor`: `#ffffff`
* `backgroundColor`: `#bd2c00`

#### :basecamp: Defaults

* En caso de no pasar ningún tema, entra por el default, que es el `dark`.
* En caso de no pasar algún color especifico se usara el correspondiente del tema.

### ❌ Errores

Cuando hay un error, una imagen también es devuelta.

Esta imagen usa el `theme: error`, y muestra el titulo del Error y un detalle de lo que sucedio.

Estas imagenes intentan respetar el ancho elegido si hubiera salido bien.

> Un error común suele ser que se intenta usar API de Usuario con nombres de Organizaciones. Tener cuidado con esto.