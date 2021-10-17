# 💳 Profile Cards Service

![Profile Cards Banner](https://user-images.githubusercontent.com/39351850/133937678-28adceb4-db43-419e-8e3f-cd087b1209bf.png)

***

## 💡 La Idea

La idea de este proyecto es tener un grupo de API que devuelvan datos pero en forma de Imagenes, para poder usarlas en archivos Markdown como los pérfiles.

Al ser imagenes esto permite que cada vez que se renderiza la imagen, osea cada vez que se llama a la API, entrega datos "actualizados" sin necesidad de modificar el archivo. De esta manera **se pueden crear pérfiles mucho más dinamicos**.

## 🔧 Aspectos Técnicos Generales

### 🔗 URL Base
* `https://rgp-cards-service.vercell.app`

### ⛔ Limites
Las API relacionadas con Github :octocat: tienen un **limite de 5 mil llamadas por Hora**.

Es por esta razón que se intenta settear el cache en 30 minutos.

### 🔺 Infra
Todo el "servicio" esta alojado en [Vercel](https://vercel.com), especificamente se usan las **Serverless Functions**

## 🥇 Créditos
Este proyecto esta inspirado en la idea de [anuraghazra](https://github.com/anuraghazra):

[![github-readme-stats](https://github-readme-stats.vercel.app/api/pin/?username=anuraghazra&repo=github-readme-stats&theme=buefy)](https://github.com/anuraghazra/github-readme-stats#wakatime-week-stats)

Por lo que si les gusta este proyecto, apoyen al original también.

### ➖ Diferencias

Mi proyecto tiene modificaciones con respecto al original:

* No tiene todas las API (falta la del Wakatime)
* La API para "fijar" repositorios incluia cualquier repo, la separé en 2 (por usuario y por organización).
* La API de los Stats de Usuarios originalmente tiene un "ranking", la mia tiene en su lugar la cantidad de años desde la creación del usuario y la barra de progreso refleja la comparación contra la creación de Github :octocat: 
* La API de los lenguajes originalmente solo toma los 5 mas usados, la mia tiene en cuenta todos. Además aprovecha todo el ancho para encolumnar
* Todas las API se puede modificar el ancho, y por consiguiente se trata de ajustar (centrar) la información para aprovechar lo mejor posible el espacio.

### ❓ Por qué no extender el Fork ?

> O mandar un PR para colaborar ?

Porque el código original me parecia muy poco extensible, era díficil tocar algo sin desarmar otra cosa. Al reorganizar el código, las API también las reorganize, y eso hizo que aparezcan nuevas oportunidades como extender sobre Organizaciones, u otros datos como packages de NPM.


