# Gatinos

Aplicación web para gestionar colonias de gatos callejeros: las colonias con su ubicación y contacto, los gatos de cada una y su estado (vacunado, esterilizado con método CER, salud), y el histórico de los que han salido.

Es el front de [ColoniasFelinas](https://github.com/japozodev/ColoniasFelinas), la API REST en Spring Boot que guarda los datos. La hice en el ciclo de DAW, en el módulo de Desarrollo Web en Entorno Servidor (curso 24/25).

Node, Express y Handlebars, con Bootstrap para la maqueta. Tests con Jest y Supertest.

![Listado de colonias con su foto, descripción y ubicación](.github/capturas/colonias.webp)

## Qué hace

- **Colonias**: listado, ficha con sus gatos, alta, edición y borrado.
- **Gatos**: listado, ficha, alta en una colonia y edición. La salud sale de si está vacunado y esterilizado, y se marca con un color en cada tarjeta.
- **Bajas con histórico**: dar de baja un gato le pone fecha de salida y pasa a la lista de gatos que han salido de las colonias, en vez de desaparecer.
- **Errores controlados**: si la API no responde, se muestra una página 500 propia.

![Ficha de una colonia con sus gatos](.github/capturas/colonia.webp)

![Ficha de un gato: datos, salud y colonia](.github/capturas/gato.webp)

## Cómo está hecha

```mermaid
flowchart LR
    U([Navegador]) --> R[routes]
    R --> C[controllers]
    C --> S[services]
    S --> Re[repositories]
    Re -- "axios · HTTP / JSON" --> A["API ColoniasFelinas<br/>Spring Boot"]
    C -- render --> V[views Handlebars]
```

| Carpeta | Qué hay |
|---|---|
| `routes/` | Rutas de colonias y gatos |
| `controllers/` | Recogen la petición, llaman al servicio y pintan la vista |
| `services/` | Lógica de la aplicación entre el controlador y los datos |
| `repositories/` | Llamadas a la API con axios |
| `views/` | Plantillas Handlebars: layout, colonias, gatos y 500 |
| `public/` | CSS, JS del navegador e imágenes |
| `test/` | Tests unitarios de los repositorios y de integración de las rutas |
| `data/` | JSON de ejemplo para los tests |

![Listado de gatos con su estado de salud](.github/capturas/gatos.webp)

## Arrancarla

Necesita la [API](https://github.com/japozodev/ColoniasFelinas) levantada (por defecto en `http://localhost:4040`) y Node 18 o superior.

```sh
npm install
npm start          # http://localhost:3000
```

| Variable | Por defecto |
|---|---|
| `API_URL` | `http://localhost:4040` |
| `PORT` | `3000` |

## Tests

```sh
npm test
```

21 tests en 4 suites. Los de los repositorios simulan axios con Jest; los de integración lanzan peticiones reales a las rutas con Supertest, así que necesitan la API levantada con algún dato.

Las fotos de gatos y colonias son de uso libre (Creative Commons) y solo tienen fines educativos.
