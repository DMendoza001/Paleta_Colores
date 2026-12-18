# Studio de Paletas de Colores para Interfaces Web & HTML

Colección completa de **28 paletas profesionales** (19 con fondo claro + 9 con fondo oscuro) diseñadas para aplicaciones web, dashboards financieros, sistemas de ventas CRM y reportes analíticos, con **títulos en tonos oscuros armónicos** para garantizar legibilidad, elegancia y alto contraste.

---

## 📌 Regla General de Diseño: Cabecera / Título del Dashboard

> **Regla Obligatoria de Armonía Visual:**
> En cualquier dashboard donde se aplique una de estas paletas (sea de **Fondo Claro** o de **Fondo Oscuro**), la **zona del título / banner superior del dashboard** (`headerBanner`) **SIEMPRE** debe cumplir:
> 1. **Color de Fondo de la Cabecera (`headerBg` / `--color-header-bg` y `--color-header-gradient`):** Utiliza **siempre el tono oscuro** de la paleta de colores aplicada (nunca un fondo blanco o claro).
> 2. **Color del Título Principal (`headerText` / `--color-header-text`):** Siempre en **blanco (`#FFFFFF`)** o color muy claro de máximo contraste.
> 3. **Color de Subtítulos, Categorías y Badges de Cabecera (`headerSubtext` / `--color-header-subtext`):** Siempre en el **tono claro armónico** de la propia paleta aplicada (evitando usar tonos oscuros o medios sobre el fondo oscuro de la cabecera).

---

## 📊 Regla General de Diseño: Matrices y Tablas de Datos

> **Regla de Sobriedad, Jerarquía y Controles Condicionales en Matrices:**
> Para evitar matrices visualmente saturadas, todas las tablas/matrices del dashboard deben regirse por estos **4 principios**:
>
> 1. **Cero Iconografía Decorativa en Filas y Celdas:**
>    - **Prohibido** usar iconos decorativos junto a nombres de divisiones, categorías, cuentas, vendedores o métricas (sin iconos de carpetas, edificios, monedas, emojis ni flechas decorativas en las celdas).
>    - La lectura debe descansar 100% en la tipografía, la alineación y el espaciado.
>
> 2. **Sobriedad Cromática (Sin colores innecesarios):**
>    - **Superficie y Bordes:** Fondo limpio (`cardBg` / `--color-surface`) con líneas divisorias sutiles (`cardBorder` / `--color-border`).
>    - **Cabecera (`<thead>`) y Pie (`<tfoot>`):** Se diferencian únicamente con un fondo neutro translúcido (`rgba(0,0,0,0.03)` en tema claro y `rgba(0,0,0,0.25)` en tema oscuro), nunca con fondos sólidos estridentes.
>    - **Celdas de Datos (`<tbody>`):** Texto neutro uniforme (`textColor` / `--color-text`). No se colorean columnas ni celdas de datos sin necesidad.
>    - **Acentos Puntuales:** El color de acento (`tableAccent` / `headingColor`) se reserva exclusivamente para los **totales consolidados en el pie de tabla (`<tfoot>`)** y, como máximo, un badge semántico discreto (fondo al `15%` de opacidad) si existe una columna de estado/volatilidad.
>
> 3. **Contraste Tipográfico (Texto vs. Número):**
>    - **Primera columna (Dimensión / Concepto):** Fuente `sans-serif` (`Plus Jakarta Sans`), alineada a la izquierda.
>    - **Columnas de métricas y valores:** Fuente `monospace` (`JetBrains Mono`) para alineación vertical exacta de cifras, decimales, porcentajes y monedas.
>
> 4. **Regla Condicional de Jerarquía (Botones Expandir / Contraer):**
>    - La cantidad de niveles en las filas depende de lo que el análisis requiera mostrar, pero los controles de jerarquía siguen una **condición estricta (`SI Y SOLO SI`)**:
>    - **Caso A — Matriz de 1 solo nivel (Plana):** **NO** debe mostrar botones de *"Expandir / Contraer"* en la cabecera ni indicadores en las filas.
>    - **Caso B — Matriz con más de 1 nivel en las filas (Jerárquica / Padre-Hijo):** **SI Y SOLO SI** existen 2 o más niveles en las filas:
>      1. Se habilitan en la cabecera de la matriz los botones discretos **"Expandir todo"** y **"Contraer todo"** (con diseño neutro en borde sutil, sin colores llamativos).
>      2. Las filas padre llevan únicamente un chevron minimalista (`▸` contraído / `▾` expandido) sin ningún otro icono adicional.
>      3. Los subniveles se distinguen por **sangría progresiva** (`padding-left` incremental por nivel) y variación de peso tipográfico (`font-bold`/`font-semibold` para niveles padre y `font-normal` con ligera opacidad `85%` para niveles hijos).

---

## 🚀 Archivos Principales del Proyecto

- **[`index.html`](file:///g:/Proyectos_GitHub/Paleta_Colores/index.html)**: Portal web unificado con diseño corporativo institucional. Contiene las **28 paletas completas** (19 de fondo claro + 9 de fondo oscuro), simulador de dashboard en tiempo real que aplica la regla general de cabecera oscura con texto claro, gráficos interactivos de barras (8 series) y líneas (Chart.js), tarjetas KPI, matrices de datos con subniveles jerárquicos y controles condicionales, selector con filtros de categoría y botones para descargar cada `.json` o copiar variables CSS `:root`.
- **[`paletas_totales.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/paletas_totales.json)**: Archivo JSON unificado con el catálogo completo de las 28 paletas listo para ser importado en aplicaciones React, Vue, Angular o HTML/JS.
- **[`REGLAS_DISENO_DASHBOARD.md`](file:///g:/Proyectos_GitHub/Paleta_Colores/REGLAS_DISENO_DASHBOARD.md)**: Manual independiente de lineamientos de diseño visual para ser compartido o consumido en otros proyectos.

---

## 🎨 Catálogo Completo de Paletas (28 Variantes)

### ☀️ Paletas con Fondo Claro (19 Opciones)

| Archivo JSON | Nombre de la Paleta | Fondo (`background`) | Superficie (`cardBg`) | Fondo Cabecera (`headerBg`) | Texto Cabecera (`headerText` / `headerSubtext`) |
|---|---|:---:|:---:|:---:|:---:|
| [`PaletaFinanza_Industrial.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaFinanza_Industrial.json) | **Pantone Industrial** | `#F2F4F8` | `#FFFFFF` | `#38353B` → `#434B57` | `#FFFFFF` / `#E2D5B5` |
| [`PaletaComite_Negocios.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaComite_Negocios.json) | **Comité de Negocios (Pantone Blue & Grey)** | `#F4F6F9` | `#FFFFFF` | `#353A4C` → `#3C3F4A` | `#FFFFFF` / `#C6D2E0` |
| [`PaletaRico_Alimentos.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaRico_Alimentos.json) | **Rico Alimentos Corporativo** | `#F6F7F9` | `#FFFFFF` | `#273147` → `#313544` | `#FFFFFF` / `#EAD084` |
| [`PaletaRico_TrigoPizarra.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaRico_TrigoPizarra.json) | **Rico Agroindustrial (Trigo & Pizarra)** | `#F8F7F4` | `#FFFFFF` | `#2B3548` → `#37435A` | `#FFFFFF` / `#E8D192` |
| [`PaletaComite_Directorio.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaComite_Directorio.json) | **Comité Ejecutivo (Azul & Arena)** | `#F5F6F8` | `#FFFFFF` | `#353A4C` → `#464E63` | `#FFFFFF` / `#D2DCE8` |
| [`PaletaDMendoza_Maquila.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaDMendoza_Maquila.json) | **DMendoza Maquila Acero & Cian** | `#F3F7FA` | `#FFFFFF` | `#244358` → `#1A3445` | `#FFFFFF` / `#B8D4E1` |
| [`PaletaDMendoza_Rendimientos.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaDMendoza_Rendimientos.json) | **DMendoza Rendimientos & Eficiencia** | `#F4F7F8` | `#FFFFFF` | `#273240` → `#1B2430` | `#FFFFFF` / `#A8CCC4` |
| [`PaletaDMendoza_VerdeCorporativo.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaDMendoza_VerdeCorporativo.json) | **DMendoza Verde Corporativo** | `#F3F8F7` | `#FFFFFF` | `#173B3D` → `#112B2C` | `#FFFFFF` / `#ABCDC6` |
| [`PaletaDMendoza_VerdesProfundos.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaDMendoza_VerdesProfundos.json) | **DMendoza Verdes Profundos** | `#F4F8F7` | `#FFFFFF` | `#183333` → `#102424` | `#FFFFFF` / `#B8DDD7` |
| [`PaletaDMendoza_Azules.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaDMendoza_Azules.json) | **DMendoza Azules de Gestión** | `#F3F7FB` | `#FFFFFF` | `#13273D` → `#0C1A2B` | `#FFFFFF` / `#ADC7DC` |
| [`PaletaDMendoza_VinoReserva.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaDMendoza_VinoReserva.json) | **DMendoza Vino & Ciruela Noble** | `#FAF5F6` | `#FFFFFF` | `#3F1823` → `#2A0E16` | `#FFFFFF` / `#DFC2CB` |
| [`PaletaTorre_Control.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaTorre_Control.json) | **Torre de Control (Navy & Gold)** | `#EDF3F8` | `#FFFFFF` | `#072544` → `#144A86` | `#FFFFFF` / `#D9E8F7` |
| [`PaletaAzules_CRMPipeline.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaAzules_CRMPipeline.json) | **CRM Pipeline Blue** | `#E9EFF6` | `#FFFFFF` | `#0F2238` → `#1D4A74` | `#FFFFFF` / `#B9D2E8` |
| [`PaletaFinanza_FintechEmerald.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaFinanza_FintechEmerald.json) | **Fintech Emerald** | `#F0FDF4` | `#FFFFFF` | `#064E3B` → `#047857` | `#FFFFFF` / `#6EE7B7` |
| [`PaletaFinanza_WallStreetNavy.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaFinanza_WallStreetNavy.json) | **Wall Street Classic Navy** | `#F8FAFC` | `#FFFFFF` | `#0F172A` → `#1E3A8A` | `#FFFFFF` / `#93C5FD` |
| [`PaletaFinanza_RiskYieldAmber.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaFinanza_RiskYieldAmber.json) | **Risk & Yield Amber** | `#FFFBEB` | `#FFFFFF` | `#451A03` → `#78350F` | `#FFFFFF` / `#FDE68A` |
| [`PaletaAzules_NordicGlacier.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaAzules_NordicGlacier.json) | **Nordic Glacier & Frost** | `#F4F8FC` | `#FFFFFF` | `#0F2744` → `#1A365D` | `#FFFFFF` / `#BEE3F8` |
| [`PaletaAzules_PetrolTeal.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaAzules_PetrolTeal.json) | **Petrol Blue & Teal** | `#F0FDFA` | `#FFFFFF` | `#082F3B` → `#164E63` | `#FFFFFF` / `#67E8F9` |
| [`PaletaAzules_SlateSteel_Light.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaAzules_SlateSteel_Light.json) | **Slate Steel & Aeronaval Light** | `#FFFFFF` | `#F8FAFC` | `#0F172A` → `#1E293B` | `#FFFFFF` / `#CBD5E1` |

### 🌙 Paletas con Fondo Oscuro (9 Opciones)

| Archivo JSON | Nombre de la Paleta | Fondo (`background`) | Superficie (`cardBg`) | Fondo Cabecera (`headerBg`) | Texto Cabecera (`headerText` / `headerSubtext`) |
|---|---|:---:|:---:|:---:|:---:|
| [`PaletaComite_Negocios_Dark.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaComite_Negocios_Dark.json) | **Comité de Negocios Dark** | `#1C202B` | `#262B3A` | `#262B3A` → `#1C202B` | `#FFFFFF` / `#C6D2E0` |
| [`PaletaRico_Alimentos_Dark.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaRico_Alimentos_Dark.json) | **Rico Alimentos Dark** | `#1A2232` | `#273147` | `#273147` → `#1A2232` | `#FFFFFF` / `#EAD084` |
| [`PaletaFinanza_BloombergDarkTitanium.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaFinanza_BloombergDarkTitanium.json) | **Terminal Dark Titanium** | `#0B0F19` | `#141C2E` | `#141C2E` → `#0B0F19` | `#FFFFFF` / `#FBBF24` |
| [`PaletaFinanza_DefiCyberViolet.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaFinanza_DefiCyberViolet.json) | **Modern DeFi Violet** | `#120D29` | `#1D163F` | `#1D163F` → `#120D29` | `#FFFFFF` / `#C7D2FE` |
| [`PaletaFinanza_PrivateEquityCrimson.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaFinanza_PrivateEquityCrimson.json) | **Private Equity Crimson** | `#1E020A` | `#2E0511` | `#2E0511` → `#1E020A` | `#FFFFFF` / `#FECDD3` |
| [`PaletaAzules_DeepOceanic.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaAzules_DeepOceanic.json) | **Deep Oceanic Enterprise** | `#030E1F` | `#081A36` | `#081A36` → `#030E1F` | `#FFFFFF` / `#B3D6FF` |
| [`PaletaAzules_CyberElectric.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaAzules_CyberElectric.json) | **Cyber Electric Blue** | `#040F24` | `#091A3D` | `#091A3D` → `#040F24` | `#FFFFFF` / `#93C5FD` |
| [`PaletaAzules_SlateSteel.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaAzules_SlateSteel.json) | **Slate Steel & Aeronaval** | `#0A0F19` | `#131C2D` | `#131C2D` → `#0A0F19` | `#FFFFFF` / `#CBD5E1` |
| [`PaletaAzules_MidnightOLED.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaAzules_MidnightOLED.json) | **Midnight Sapphire OLED** | `#010E14` | `#031A26` | `#031A26` → `#010E14` | `#FFFFFF` / `#7DD3FC` |
| [`PaletaRico_Alimentos.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaRico_Alimentos.json) | **Rico Alimentos Corporativo** | `#F6F7F9` | `#FFFFFF` | `#273147` → `#313544` | `#FFFFFF` / `#EAD084` |
| [`PaletaRico_TrigoPizarra.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaRico_TrigoPizarra.json) | **Rico Agroindustrial (Trigo & Pizarra)** | `#F8F7F4` | `#FFFFFF` | `#2B3548` → `#37435A` | `#FFFFFF` / `#E8D192` |
| [`PaletaComite_Directorio.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaComite_Directorio.json) | **Comité Ejecutivo (Azul & Arena)** | `#F5F6F8` | `#FFFFFF` | `#353A4C` → `#464E63` | `#FFFFFF` / `#D2DCE8` |
| [`PaletaAzules_CRMPipeline.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaAzules_CRMPipeline.json) | **CRM Pipeline Blue** | `#E9EFF6` | `#FFFFFF` | `#0F2238` → `#1D4A74` | `#FFFFFF` / `#B9D2E8` |
| [`PaletaFinanza_FintechEmerald.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaFinanza_FintechEmerald.json) | **Fintech Emerald** | `#F0FDF4` | `#FFFFFF` | `#064E3B` → `#047857` | `#FFFFFF` / `#6EE7B7` |
| [`PaletaFinanza_WallStreetNavy.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaFinanza_WallStreetNavy.json) | **Wall Street Classic Navy** | `#F8FAFC` | `#FFFFFF` | `#0F172A` → `#1E3A8A` | `#FFFFFF` / `#93C5FD` |
| [`PaletaFinanza_RiskYieldAmber.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaFinanza_RiskYieldAmber.json) | **Risk & Yield Amber** | `#FFFBEB` | `#FFFFFF` | `#451A03` → `#78350F` | `#FFFFFF` / `#FDE68A` |
| [`PaletaAzules_NordicGlacier.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaAzules_NordicGlacier.json) | **Nordic Glacier & Frost** | `#F4F8FC` | `#FFFFFF` | `#0F2744` → `#1A365D` | `#FFFFFF` / `#BEE3F8` |
| [`PaletaAzules_PetrolTeal.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaAzules_PetrolTeal.json) | **Petrol Blue & Teal** | `#F0FDFA` | `#FFFFFF` | `#082F3B` → `#164E63` | `#FFFFFF` / `#67E8F9` |
| [`PaletaAzules_SlateSteel_Light.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaAzules_SlateSteel_Light.json) | **Slate Steel & Aeronaval Light** | `#FFFFFF` | `#F8FAFC` | `#0F172A` → `#1E293B` | `#FFFFFF` / `#CBD5E1` |

### 🌙 Paletas con Fondo Oscuro (9 Opciones)

| Archivo JSON | Nombre de la Paleta | Fondo (`background`) | Superficie (`cardBg`) | Fondo Cabecera (`headerBg`) | Texto Cabecera (`headerText` / `headerSubtext`) |
|---|---|:---:|:---:|:---:|:---:|
| [`PaletaComite_Negocios_Dark.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaComite_Negocios_Dark.json) | **Comité de Negocios Dark** | `#1C202B` | `#262B3A` | `#262B3A` → `#1C202B` | `#FFFFFF` / `#C6D2E0` |
| [`PaletaRico_Alimentos_Dark.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaRico_Alimentos_Dark.json) | **Rico Alimentos Dark** | `#1A2232` | `#273147` | `#273147` → `#1A2232` | `#FFFFFF` / `#EAD084` |
| [`PaletaFinanza_BloombergDarkTitanium.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaFinanza_BloombergDarkTitanium.json) | **Terminal Dark Titanium** | `#0B0F19` | `#141C2E` | `#141C2E` → `#0B0F19` | `#FFFFFF` / `#FBBF24` |
| [`PaletaFinanza_DefiCyberViolet.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaFinanza_DefiCyberViolet.json) | **Modern DeFi Violet** | `#120D29` | `#1D163F` | `#1D163F` → `#120D29` | `#FFFFFF` / `#C7D2FE` |
| [`PaletaFinanza_PrivateEquityCrimson.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaFinanza_PrivateEquityCrimson.json) | **Private Equity Crimson** | `#1E020A` | `#2E0511` | `#2E0511` → `#1E020A` | `#FFFFFF` / `#FECDD3` |
| [`PaletaAzules_DeepOceanic.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaAzules_DeepOceanic.json) | **Deep Oceanic Enterprise** | `#030E1F` | `#081A36` | `#081A36` → `#030E1F` | `#FFFFFF` / `#B3D6FF` |
| [`PaletaAzules_CyberElectric.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaAzules_CyberElectric.json) | **Cyber Electric Blue** | `#040F24` | `#091A3D` | `#091A3D` → `#040F24` | `#FFFFFF` / `#93C5FD` |
| [`PaletaAzules_SlateSteel.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaAzules_SlateSteel.json) | **Slate Steel & Aeronaval** | `#0A0F19` | `#131C2D` | `#131C2D` → `#0A0F19` | `#FFFFFF` / `#CBD5E1` |
| [`PaletaAzules_MidnightOLED.json`](file:///g:/Proyectos_GitHub/Paleta_Colores/PaletaAzules_MidnightOLED.json) | **Midnight Sapphire OLED** | `#010E14` | `#031A26` | `#031A26` → `#010E14` | `#FFFFFF` / `#7DD3FC` |

---

## 🛠️ Cómo Usar los Archivos JSON en Proyectos Web

### 1. Inyección Directa como Variables CSS (`:root`)
Cada JSON incluye la propiedad `cssVariables` y el bloque `headerBanner`. Por **regla general de diseño**, la zona del título/cabecera del dashboard siempre utiliza como fondo el tono oscuro de la paleta aplicada y el texto en blanco (`#FFFFFF`) o color claro armónico de la propia paleta:

```css
:root {
  /* Regla General Cabecera Dashboard: Siempre Fondo Oscuro de la Paleta + Texto Blanco/Claro */
  --color-header-bg: #2E2A2F;
  --color-header-gradient: linear-gradient(135deg, #2E2A2F 0%, #252C37 100%);
  --color-header-text: #FFFFFF;
  --color-header-subtext: #F4D03F;

  --color-heading: #18181B;    /* Color oscuro para títulos */
  --color-text: #3F3C40;       /* Texto de lectura */
  --color-text-muted: #71717A; /* Texto secundario */
  --color-primary: #F4D03F;    /* Acento principal */
  --color-secondary: #BAA063;  /* Acento secundario */
  --color-bg: #F2F4F8;         /* Fondo de página */
  --color-surface: #FFFFFF;    /* Fondo de tarjetas */
  --color-border: #E2E8F0;     /* Bordes */
}

/* Cabecera / Banner Principal del Dashboard */
.dashboard-header-banner {
  background: var(--color-header-gradient, var(--color-header-bg));
  color: var(--color-header-text);
}

.dashboard-header-banner .subtitle,
.dashboard-header-banner .badge {
  color: var(--color-header-subtext);
}

/* Aplicación en elementos HTML */
h1, h2, h3, h4, h5, h6 {
  color: var(--color-heading);
}

body {
  background-color: var(--color-bg);
  color: var(--color-text);
}

.card {
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
}
```

### 2. Uso en JavaScript / Chart.js

```javascript
import palette from './PaletaFinanza_Industrial.json';

// Aplicar regla general de cabecera del dashboard (fondo oscuro + texto blanco/claro)
const headerBanner = document.querySelector('.dashboard-header-banner');
if (headerBanner) {
  headerBanner.style.background = palette.headerBanner.gradient || palette.headerBanner.background;
  headerBanner.style.color = palette.headerBanner.textColor; // #FFFFFF
}

// Configurar títulos y textos dinámicamente
document.querySelectorAll('h1, h2, h3').forEach(el => {
  el.style.color = palette.typography.headingColor;
});

// Configurar gráficos de Chart.js
const myChart = new Chart(ctx, {
  type: 'bar',
  data: {
    labels: ['Q1', 'Q2', 'Q3', 'Q4'],
    datasets: [{
      label: 'Rendimiento',
      data: [12, 19, 3, 5],
      backgroundColor: palette.chartColors // Usa la paleta de datos de 8 colores
    }]
  }
});
```

---

## 📖 Instrucciones de Visualización Local

Para abrir cualquiera de los tableros interactivos:
1. Haz doble clic en [`index.html`](file:///c:/DENNIS_MENDOZA/Proyectos_GitHub/Paleta_Colores/index.html) desde el Explorador de Archivos de Windows, o ábrelo con tu navegador preferido (*Chrome, Edge, Firefox*).
2. Usa los botones de filtro **"Todas"**, **"Finanzas & Oro"** o **"Azules & CRM"** para explorar las tarjetas.
3. Haz clic en **"Descargar .json"** en cualquier paleta para descargar su archivo adaptado para desarrollo web.

