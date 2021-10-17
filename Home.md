# Profile Cards Service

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

* [![github-readme-stats](https://github-readme-stats.vercel.app/api/pin/?username=anuraghazra&repo=github-readme-stats&theme=buefy)](https://github.com/anuraghazra/github-readme-stats#wakatime-week-stats)

Mi proyecto tiene algunas modificaciones.


