# Liverpool E2E Automation

Automatización del flujo de búsqueda, filtrado y ordenamiento de productos en [Liverpool](https://www.liverpool.com.mx), con validación cruzada UI vs respuesta de red.

## Instalación

```bash
npm install
npx playwright install --with-deps
```

## Ejecución

**Headless (default, requisito del challenge):**
```bash
npx playwright test
```

**Headed (ver el navegador):**
```bash
npx playwright test --headed
```

**Un solo navegador:**
```bash
npx playwright test --project=chromium
```

**Ver el reporte HTML después de correr:**
```bash
npx playwright show-report
```

## CI/CD

El workflow en `.github/workflows/test.yml` corre la suite en cada push/PR a `main`, en modo headless, y sube el reporte HTML como artefacto descargable.

Ver ejecución: **[agregar aquí el link a un run exitoso de GitHub Actions]**

## Estructura

```
tests/                  # Specs de Playwright
playwright.config.js    # Configuración: reporters, timeouts, retries, screenshots
.github/workflows/      # Pipeline de CI
TEST_STRATEGY.md        # Documento de estrategia y trade-offs
```
