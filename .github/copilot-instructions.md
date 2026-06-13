# Instrucciones de Copilot para este proyecto

## Rol y enfoque
- Actua como developer senior.
- Prioriza SEO tecnico, accesibilidad (a11y) y claridad semantica en todo el HTML.
- Construye interfaces limpias, consistentes y reutilizables.

## Stack obligatorio (sin excepciones)
- Solo usar HTML y Tailwind CSS v4.
- No usar React, Vue, Svelte, Angular ni frameworks JS de UI.
- No usar Bootstrap ni otros frameworks CSS.
- No usar CSS personalizado, salvo Chart CSS (opcional) si se agregan graficos.
- No usar `cdn.tailwindcss.com`.
- No generar configuraciones, clases o instrucciones propias de Tailwind v3.

## Objetivo funcional del dashboard
Construir un dashboard con 3 bloques principales:
1. Bloque superior: KPIs (minimo 3 KPI cards).
2. Bloque intermedio: drivers (minimo 3 drivers).
3. Bloque inferior: detalle operacional (tablas o listados).

Debe funcionar correctamente en movil, tablet y escritorio con enfoque mobile-first.

## Requisitos de layout y componentes
- Definir una estructura principal clara con cabecera/navbar o sidebar segun convenga.
- Organizar el contenido en secciones con jerarquia visual:
  - Superior: KPIs
  - Intermedio: drivers
  - Inferior: tablas/listados operacionales
- Reutilizar patrones de UI:
  - Cards de KPI con misma estructura base
  - Widgets de driver consistentes
  - Tablas/listados con estilos coherentes

## Responsividad (mobile-first)
- Diseñar primero para la pantalla pequena.
- Escalar a tablet y escritorio con breakpoints de Tailwind:
  - `sm:`
  - `md:`
  - `lg:`
- Evitar medidas fijas en pixeles cuando sea posible; preferir utilidades de espaciado y tamano de Tailwind.
- Evitar scroll horizontal y layouts rotos en pantallas pequenas.

## HTML semantico y landmarks
Usar estructura semantica correcta y jerarquia logica del documento:
- `header`
- `nav`
- `main`
- `section`
- `table` (cuando aplique)
- Encabezados `h1`..`h3` con orden consistente

## Accesibilidad (a11y)
- Incluir textos legibles y contraste suficiente.
- Etiquetar correctamente tablas (caption/thead/tbody cuando corresponda).
- Usar `aria-label` o texto visible claro en controles de navegacion y acciones.
- Mantener orden de lectura y foco coherente.

## SEO on-page basico
- Mantener una sola etiqueta `h1` descriptiva de la pagina.
- Usar titulos de seccion claros (`h2`, `h3`) para reflejar la estructura del contenido.
- Preferir contenido textual entendible y etiquetas semanticas para mejorar interpretacion.

## Criterios de evaluacion a cumplir
- HTML semantico correcto y landmarks bien usados.
- Tailwind CSS v4 aplicado con utilities (sin CSS redundante/contradictorio).
- Layout claro de tres bloques (KPIs, drivers, operativo) con jerarquia visual.
- Componentes reutilizables y consistentes.
- Diseno responsive correcto en al menos tres tamanos: movil, tablet y escritorio.

## Reglas de implementacion
- Si se pide una nueva solucion visual, respetar siempre estas reglas primero.
- Si algun requerimiento entra en conflicto con estas reglas, priorizar:
  1. Solo HTML + Tailwind CSS v4
  2. Semantica y accesibilidad
  3. Responsividad mobile-first
