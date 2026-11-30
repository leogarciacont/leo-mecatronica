---
layout: default
title: "01 · Inicio"
nav_order: 1
---

# Mi portafolio

Bienvenido a mi portafolio de proyectos y prácticas de ingeniería. Aquí reúno trabajos de programación, electrónica, diseño y fabricación digital, además de experiencias de mi formación en mecatrónica.

**Selecciona una sección para abrirla en una pestaña nueva.** Así puedes revisar varios proyectos sin perder esta página de inicio.

<style>
.portfolio-links{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,255px),1fr));gap:14px;margin:22px 0 32px}
.portfolio-link{display:flex;flex-direction:column;gap:8px;text-decoration:none!important;padding:20px;border:1px solid #d5dde4;border-radius:12px;background:#fff;box-shadow:0 2px 8px rgba(13,33,55,.035);transition:transform .15s ease,box-shadow .15s ease,border-color .15s ease}
.portfolio-link:hover,.portfolio-link:focus-visible{transform:translateY(-2px);border-color:#6e95ae;box-shadow:0 7px 20px rgba(22,46,66,.11)}
.portfolio-link strong{font-size:1.02rem;color:#223a4b}
.portfolio-link span{font-size:.9rem;color:#566979;line-height:1.55}
.portfolio-link small{font-size:.75rem;font-weight:650;color:#326a86;margin-top:auto;padding-top:8px}
@media (prefers-color-scheme:dark){.portfolio-link{background:transparent;border-color:#63707c}.portfolio-link strong{color:inherit}.portfolio-link span{color:inherit}.portfolio-link small{color:inherit}}
</style>

<div class="portfolio-links">
  <a class="portfolio-link" href="{{ '/04-estilos/' | relative_url }}" target="_blank" rel="noopener noreferrer">
    <strong>02 · Acerca de mí</strong>
    <span>Mi formación, intereses, experiencia y objetivos.</span>
    <small>Abrir sección ↗</small>
  </a>
  <a class="portfolio-link" href="{{ '/03-markdown/' | relative_url }}" target="_blank" rel="noopener noreferrer">
    <strong>03 · Semana 1</strong>
    <span>Proceso de creación y personalización del portafolio en GitHub Pages.</span>
    <small>Abrir sección ↗</small>
  </a>
  <a class="portfolio-link" href="{{ '/02-reporte1/' | relative_url }}" target="_blank" rel="noopener noreferrer">
    <strong>04 · Reporte Arduino</strong>
    <span>Prácticas con LEDs, entradas digitales, condiciones y servomotores, con demostraciones en video.</span>
    <small>Abrir sección ↗</small>
  </a>
  <a class="portfolio-link" href="{{ '/05-juego/' | relative_url }}" target="_blank" rel="noopener noreferrer">
    <strong>05 · THE GAME KNOWS</strong>
    <span>Videojuego de supervivencia con mecánicas de sigilo.</span>
    <small>Abrir sección ↗</small>
  </a>
  <a class="portfolio-link" href="{{ '/06-brazo/' | relative_url }}" target="_blank" rel="noopener noreferrer">
    <strong>06 · Brazo robótico</strong>
    <span>Diseño y control de un brazo robótico mediante Arduino y potenciómetros.</span>
    <small>Abrir sección ↗</small>
  </a>
  <a class="portfolio-link" href="{{ '/07-cubo/' | relative_url }}" target="_blank" rel="noopener noreferrer">
    <strong>07 · Cubo de MDF</strong>
    <span>Diseño, corte láser y ensamble de piezas.</span>
    <small>Abrir sección ↗</small>
  </a>
  <a class="portfolio-link" href="{{ '/08-impresion-3d/' | relative_url }}" target="_blank" rel="noopener noreferrer">
    <strong>08 · Impresión 3D</strong>
    <span>La abeja que diseñé yo frente al gólem de cobre generado con IA: del CAD a la impresión y comparación de procesos.</span>
    <small>Abrir sección ↗</small>
  </a>
  <a class="portfolio-link" href="{{ '/09-cnc/' | relative_url }}" target="_blank" rel="noopener noreferrer">
    <strong>09 · CNC con lápiz 3D</strong>
    <span>Diseño y montaje de una CNC de tres ejes, hardware y adaptación de la herramienta.</span>
    <small>Abrir sección ↗</small>
  </a>
</div>
