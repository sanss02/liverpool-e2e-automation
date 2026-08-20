# Test Strategy

## ¿Qué no automatizaría en este flujo, y por qué?

- **Validación visual/estética de las tarjetas de producto** (alineación, tipografía, imágenes rotas). Esto se detecta mejor con visual regression testing (screenshot diffing) que con aserciones de contenido, y es frágil ante cualquier cambio de diseño intencional.
- **El comportamiento exacto del autocompletado de búsqueda** (qué sugerencias aparecen, en qué orden). Es lógica de ranking/relevancia que cambia con datos y no es determinista; probarlo a nivel E2E generaría falsos negativos constantes.
- **Precios y disponibilidad exactos de productos específicos.** Son datos de negocio que cambian en tiempo real (promociones, inventario); las aserciones deben validar *forma* de los datos (que exista un precio, que sea numérico) y no valores hardcodeados.

## Si Liverpool añadiera un CAPTCHA al flujo de búsqueda

No se debe intentar resolver el CAPTCHA de forma automática (viola términos de servicio y es frágil). En su lugar:
1. Usar un entorno de prueba con IP/cuenta en whitelist (común en QA de e-commerce, coordinado con el equipo de plataforma).
2. Si no es posible, mockear la respuesta del backend a nivel de red (`page.route()`) para bypassear el CAPTCHA en el entorno de test, probando el resto del flujo contra datos controlados.
3. Documentar el CAPTCHA como un gap de cobertura E2E real y complementar con tests de integración a nivel API que no pasen por el navegador.

## Riesgos de flakiness identificados y mitigaciones aplicadas

Durante el desarrollo de esta suite se identificaron riesgos reales, no solo teóricos:

| Riesgo | Evidencia encontrada | Mitigación |
|---|---|---|
| SPA sin navegación clásica | `page.goto` con `waitUntil: 'load'` colgaba porque el sitio usa History API | Cambio a `waitUntil: 'domcontentloaded'` + esperas explícitas sobre contenido, no navegación |
| Componentes duplicados desktop/mobile en el DOM | La barra de búsqueda tiene dos `<input>` con el mismo placeholder | Selectores por `aria-label` exacto (`exact: true`) en vez de placeholder |
| Autocompletado depende de eventos de teclado reales | `fill()` no disparaba el dropdown de sugerencias; `pressSequentially()` sí | Se evitó depender del dropdown por completo: navegación directa a la URL de resultados de búsqueda, más estable entre viewports |
| Mismo componente lógico (filtros/orden) renderiza HTML distinto según viewport | El selector de "Blanco" y "ordenar" cambiaba de `data-testid` a texto plano, y de `<li role="option">` a `<input type="radio">` de MUI según el ancho de pantalla | Viewport fijo explícito (`test.use({ viewport })`) para determinismo; documentado como riesgo si el sitio cambia breakpoints |
| Latencia inconsistente específica de Chromium headless | En pruebas repetidas, Chromium falló ~4 de 6 veces en el mismo paso mientras Firefox y WebKit pasaron consistentemente — patrón consistente con posible detección de automatización, no ruido aleatorio | `retries: 2` en CI, `actionTimeout` generoso, esperas explícitas de visibilidad antes de interactuar |

## Cambios para integrar esto en un pipeline con 50+ suites

1. **Sharding**: dividir la suite con `--shard` de Playwright para paralelizar entre múltiples jobs de CI en vez de un solo runner secuencial.
2. **Tagging por prioridad**: marcar este flujo como `@smoke` o `@critical` para que corra en cada PR, mientras suites más lentas/exploratorias corren solo en un job nocturno.
3. **Aislar por dominio externo**: como este test depende de un sitio de terceros real (no un entorno de staging propio), lo separaría en un pipeline distinto con su propio presupuesto de reintentos y alertas, para que su flakiness no bloquee despliegues de otros equipos.
4. **Quarantine automático**: si un test falla de forma intermitente por 3+ ejecuciones consecutivas sin cambios de código asociados, moverlo a una suite de "cuarentena" que reporta pero no bloquea el pipeline, hasta que se investigue la causa raíz.
