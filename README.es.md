# Avíspate: el juego de las raíces de Barranquilla

[English](README.md) · **Español**

Experiencia web interactiva sobre las raíces interculturales de Barranquilla. Quien la visita recorre un camino guiado (bienvenida, inscripción, contexto, reglas, juego y agradecimiento) y juega con 40 cartas de preguntas sobre inmigración, gastronomía, música, danzas y tradiciones de la ciudad.

**Sitio en vivo:** <https://valeriaflorezs.github.io/avispate/>

## Funcionalidades

- **Recorrido por pasos** con barra de progreso: bienvenida, formulario de inscripción, video de contexto, reglas, juego y cierre.
- **Juego de cartas:** 40 cartas, cada una con una copla, una pregunta y cuatro opciones; apertura de caja, mazo y volteo de cartas animados.
- **Videos de la mascota** en la bienvenida y el cierre.
- Inscripción y comentarios con formularios de Microsoft Forms incrustados.

## Tecnologías

React 19 · TypeScript · Vite · Framer Motion · Anime.js · Oxlint · GitHub Actions · GitHub Pages

## Cómo ejecutarlo

```bash
npm install
npm run dev      # desarrollo local
npm run build    # compilación de producción en dist/
```

Cada push a `main` compila el sitio y lo publica en GitHub Pages (`.github/workflows/deploy.yml`).

## Estructura

```
src/
├── App.tsx          # navegación entre pasos
├── steps.ts         # orden y nombres de los pasos
├── components/      # un componente por paso, más cartas, barra de progreso y video de la mascota
├── data/cards.ts    # las 40 cartas de preguntas
└── hooks/, lib/     # animación de aparición y rutas de recursos
public/assets/video/ # videos de la mascota
```

## Autora

**Valeria Florez Sarmiento** · [GitHub](https://github.com/valeriaflorezs)
