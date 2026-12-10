# Carta para Dani

Página de cumpleaños con contraseña. Todo vive en un solo archivo: `index.html`.

## 1. Personalizarla (5 min)

Abre `index.html` con cualquier editor de texto (Bloc de notas, TextEdit, VS Code)
y busca el bloque que empieza con `const CARTA = {`. Ahí se cambia todo:

| Campo | Qué es |
|---|---|
| `contrasenas` | La contraseña. No importan mayúsculas, tildes ni espacios. Puedes poner varias: `["girasoles", "girasol"]` |
| `pistas` | De 1 a 4 pistas. Ella toca cada tarjetita y se voltea |
| `errores` | Lo que le dice cuando se equivoca |
| `fecha` | Fecha que sale bajo su nombre |
| `carta` | La carta. Cada texto entre comillas es un párrafo |
| `fotos` | 4 fotos. Guárdalas en la carpeta `fotos/` como `1.jpg`, `2.jpg`, `3.jpg`, `4.jpg` |
| `juntosDesde` | Fecha en que empezaron (AAAA-MM-DD). `null` para quitar el contador |
| `razones` | Las 4 tarjetitas de "cosas que amo de ti" |

Ojo: si el texto lleva comillas dobles adentro, usa comillas simples ‘así’ o escribe `\"`.

Para probarla, abre `index.html` con doble clic en el navegador.

## 2. Subirla a Vercel desde GitHub

1. Crea un repo en GitHub (puede ser privado) y sube todos estos archivos tal cual, con la carpeta `fotos`.
2. En **https://vercel.com/new** elige "Import Git Repository" y selecciona el repo.
3. Framework Preset: **Other**. No hay build ni comandos. Dale **Deploy**.
4. Cada vez que hagas un cambio en GitHub, Vercel la vuelve a publicar sola.

## 2b. O sin GitHub

1. Entra a **https://vercel.com/drop** e inicia sesión (con Google o GitHub sirve).
2. Arrastra **la carpeta completa** `carta-dani` (con `index.html` y la carpeta `fotos`).
3. Vercel te da un link tipo `carta-dani-xxxx.vercel.app`. Ese es el que le mandas a Dani.

Para cambiar algo después, vuelve a arrastrar la carpeta en el mismo proyecto.

Opcional: en el proyecto → Settings → Domains puedes cambiar el link a algo como `para-dani.vercel.app` si está libre.

## Nota

La contraseña está escrita dentro del archivo, así que alguien que sepa ver el código
fuente la podría encontrar. Para una carta de cumpleaños está perfecto.
La página tiene `noindex` para que Google no la muestre.
