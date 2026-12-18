# Guía y Reglas Generales de Diseño para Dashboards Web & HTML

Este documento define las **reglas obligatorias de diseño visual, armonía cromática, cabeceras, gráficos y matrices de datos** para construir o actualizar dashboards ejecutivos, financieros y analíticos en HTML/CSS/JS.

---

## 1. Regla General de la Cabecera / Título del Dashboard (`headerBanner`)

> **Principio de Armonía en Cabecera:**
> Sin importar si el dashboard utiliza una paleta de **Fondo Claro** o de **Fondo Oscuro**, el bloque o banner del título principal del dashboard **SIEMPRE** debe cumplir estas 4 condiciones:

1. **Fondo Oscuro de la Paleta (`--color-header-bg` / `--color-header-gradient`):**
   - La zona del título principal **siempre lleva como color de fondo el tono más oscuro de la paleta aplicada** (en gradiente suave de `135deg` entre sus dos tonos más oscuros o color sólido oscuro).
   - **Nunca** debe tener fondo blanco ni claro, incluso en temas `light`.
2. **Título Principal en Blanco (`--color-header-text`):**
   - El texto del título principal (`<h1>` / `<h4>`) debe ser **siempre blanco (`#FFFFFF`)** o el tono más claro de máximo contraste.
3. **Subtítulos, Migas de Pan y Badges en Tono Claro Armónico (`--color-header-subtext`):**
   - El texto secundario dentro de la cabecera (categoría superior, subtítulo, indicadores, píldoras de estado/fecha) debe usar **el tono claro armónico de la propia paleta** (por ejemplo: `#D6C7A1`, `#B9D2E8`, `#6EE7B7`, `#93C5FD`, `#CBD5E1`).
   - **Prohibido** usar colores oscuros o medios sobre el fondo oscuro de la cabecera, ya que pierden legibilidad.
4. **Barra Superior de Acento:**
   - Línea delgada (`height: 4px`) en la parte superior del banner con un gradiente horizontal (`90deg`) entre `--color-header-subtext` y `--color-accent`.

---

## 2. Regla General para Matrices y Tablas de Datos

> **Principio de Limpieza Visual y Jerarquía Condicional:**
> Las matrices financieras o analíticas deben priorizar la lectura rápida de datos sin ruido visual.

### 2.1. Cero Iconografía Decorativa en Filas y Celdas
- **Prohibido** colocar iconos decorativos junto a los nombres de divisiones, categorías, cuentas, centros de costo, productos o métricas (sin iconos de edificios, carpetas, monedas, flechas decorativas ni emojis en las filas).
- La distinción visual se logra **exclusivamente** con tipografía, sangría y espaciado.

### 2.2. Sobriedad Cromática (Sin colores innecesarios)
- **Contenedor y celdas:** Fondo limpio de superficie (`--color-surface`) y bordes divisorios sutiles (`--color-border`).
- **Cabecera (`<thead>`) y Pie (`<tfoot>`):** Diferenciados únicamente por un velo neutro translúcido (`rgba(0,0,0,0.03)` en fondo claro; `rgba(0,0,0,0.25)` en fondo oscuro), nunca con fondos de colores saturados.
- **Cuerpo (`<tbody>`):** Todas las celdas usan el color de texto de lectura (`--color-text`). No se colorean celdas ni columnas completas sin necesidad.
- **Uso reservado del acento:** El color `--color-accent` / `--color-heading` se aplica solo en las cifras de **Consolidado / Total (`<tfoot>`)** y, opcionalmente, un único badge discreto por fila (opacidad `10%–15%`) si existe una columna de estado o volatilidad.

### 2.3. Contraste Tipográfico (Texto vs. Números)
- **Primera columna (Dimensión / Concepto):** Fuente `sans-serif` (`Plus Jakarta Sans` o similar), alineada a la izquierda (`text-align: left`).
- **Columnas numéricas y métricas:** Fuente `monospace` (`JetBrains Mono` o `tabular-nums`) para garantizar alineación vertical perfecta de cifras, decimales, porcentajes y signos monetarios.

### 2.4. Regla Condicional de Niveles y Botones Expandir / Contraer (`SI Y SOLO SI`)
La cantidad de niveles en las filas depende de lo que el análisis requiera mostrar, pero los controles de expansión siguen esta regla estricta:

- **Caso A — Matriz de 1 solo nivel (Plana):**
  - **NO** se muestran botones de *"Expandir / Contraer"* en la barra superior de la matriz.
  - **NO** se muestran flechas ni chevrons en las filas.
- **Caso B — Matriz con más de 1 nivel en las filas (Jerárquica / Padre-Hijo):**
  - **SI Y SOLO SI** existen 2 o más niveles jerárquicos en las filas:
    1. **En la cabecera de la matriz** (esquina superior derecha) se habilitan los botones discretos **`▾ Expandir todo`** y **`▸ Contraer todo`** con estilo neutro (borde `--color-border`, texto `--color-text`, sin colores estridentes).
    2. **En las filas padre**, el único símbolo permitido antes del nombre es un chevron minimalista (`▸` contraído / `▾` expandido). Las filas hijas del último nivel no llevan ningún icono.
    3. **Sangría y peso por nivel:**
       - Nivel 1 (Padre): `font-weight: 600`, `padding-left: 1rem`.
       - Nivel 2 (Hijo): `font-weight: 400`, `padding-left: 2.25rem`, `opacity: 0.85`.
       - Nivel 3 (Sub-hijo, si existe): `font-weight: 400`, `padding-left: 3.25rem`, `opacity: 0.78`.

---

## 3. Regla de Armonía para Gráficos de Barras y Series de Datos (`chartColors`)

1. **Evitar amarillos intensos o colores fluorescentes sobre fondos claros:**
   - En paletas claras (especialmente la *Pantone Industrial Palette*), no usar amarillo canario (`#F4D03F` / `#F8CC5A`) en barras grandes, ya que satura la vista y pierde contraste sobre blanco (`#FFFFFF`).
   - En su lugar, utilizar **tonos neutros elegantes** como bronce mate (`#BAA063`), gris pizarra acero (`#4A525D`), carbón (`#2E2A2F`), grafito (`#605C5E`), acero técnico (`#878994`) y piedra taupe (`#9E988E`).
2. **Contraste entre barras adyacentes:**
   - Las dos primeras series (`chartColors[0]` y `chartColors[1]`) deben tener diferente valor tonal para que en gráficos comparativos (ej. *Ingresos vs. Costos* o *Real vs. Presupuesto*) se distingan de inmediato sin depender de colores chillones.

---

## 4. Referencia Rápida de las 28 Paletas (Claras y Oscuras)

### ☀️ 19 Paletas con Fondo Claro (`themeMode: "light"`)

| ID | Nombre | Fondo (`--color-bg`) | Card (`--color-surface`) | Cabecera Oscura (`--color-header-gradient`) | Texto Cabecera (`headerText` / `headerSubtext`) | Series Principales (`chartColors[0..3]`) |
|---|---|:---:|:---:|:---:|:---:|:---|
| `finanza-industrial` | **Pantone Industrial** | `#F2F4F8` | `#FFFFFF` | `#38353B` → `#434B57` | `#FFFFFF` / `#E2D5B5` | `#BAA063`, `#7A828E`, `#948E88`, `#A89F91` |
| `comite-negocios` | **Comité de Negocios** | `#F4F6F9` | `#FFFFFF` | `#353A4C` → `#3C3F4A` | `#FFFFFF` / `#C6D2E0` | `#5A77A8`, `#748CAB`, `#8C95A2`, `#91A6C4` |
| `rico-alimentos` | **Rico Alimentos Corporativo** | `#F6F7F9` | `#FFFFFF` | `#273147` → `#313544` | `#FFFFFF` / `#EAD084` | `#527394`, `#D4A84F`, `#6B86A2`, `#D99B52` |
| `rico-trigo-pizarra` | **Rico Agroindustrial** | `#F8F7F4` | `#FFFFFF` | `#2B3548` → `#37435A` | `#FFFFFF` / `#E8D192` | `#C89D54`, `#647C96`, `#D6B26D`, `#7E889B` |
| `comite-directorio-arena` | **Comité Ejecutivo (Azul & Arena)** | `#F5F6F8` | `#FFFFFF` | `#353A4C` → `#464E63` | `#FFFFFF` / `#D2DCE8` | `#5A77A8`, `#B8A27A`, `#778CA8`, `#8D8B88` |
| `dmendoza-maquila` | **DMendoza Maquila Acero & Cian** | `#F3F7FA` | `#FFFFFF` | `#244358` → `#1A3445` | `#FFFFFF` / `#B8D4E1` | `#3D6B88`, `#4A7C93`, `#5C8F9E`, `#729FA8` |
| `dmendoza-rendimientos` | **DMendoza Rendimientos & Eficiencia** | `#F4F7F8` | `#FFFFFF` | `#273240` → `#1B2430` | `#FFFFFF` / `#A8CCC4` | `#4CA3C7`, `#5B748C`, `#4893B3`, `#6F9EB4` |
| `dmendoza-verde-corporativo` | **DMendoza Verde Corporativo** | `#F3F8F7` | `#FFFFFF` | `#173B3D` → `#112B2C` | `#FFFFFF` / `#ABCDC6` | `#2A7C85`, `#3A8574`, `#48788E`, `#509686` |
| `dmendoza-verdes-profundos` | **DMendoza Verdes Profundos** | `#F4F8F7` | `#FFFFFF` | `#183333` → `#102424` | `#FFFFFF` / `#B8DDD7` | `#3A8280`, `#457774`, `#4D938B`, `#5C7F8C` |
| `dmendoza-azules` | **DMendoza Azules de Gestión** | `#F3F7FB` | `#FFFFFF` | `#13273D` → `#0C1A2B` | `#FFFFFF` / `#ADC7DC` | `#2B6999`, `#3E5C7D`, `#487CA8`, `#597593` |
| `dmendoza-vino-reserva` | **DMendoza Vino & Ciruela Noble** | `#FAF5F6` | `#FFFFFF` | `#3F1823` → `#2A0E16` | `#FFFFFF` / `#DFC2CB` | `#8E3B4F`, `#784755`, `#A65469`, `#8E606D` |
| `torre-control` | **Torre de Control (Navy & Gold)** | `#EDF3F8` | `#FFFFFF` | `#072544` → `#144A86` | `#FFFFFF` / `#D9E8F7` | `#154D90`, `#2B76C3`, `#1F9A6C`, `#D8A226` |
| `crm-pipeline-blue` | **CRM Pipeline Blue** | `#E9EFF6` | `#FFFFFF` | `#0F2238` → `#1D4A74` | `#FFFFFF` / `#B9D2E8` | `#37638B`, `#1D4A74`, `#6E91B3`, `#A2BFDB` |
| `fintech-emerald` | **Fintech Emerald** | `#F0FDF4` | `#FFFFFF` | `#064E3B` → `#047857` | `#FFFFFF` / `#6EE7B7` | `#10B981`, `#059669`, `#34D399`, `#047857` |
| `wallstreet-navy` | **Wall Street Classic Navy** | `#F8FAFC` | `#FFFFFF` | `#0F172A` → `#1E3A8A` | `#FFFFFF` / `#93C5FD` | `#1D4ED8`, `#2563EB`, `#3B82F6`, `#1E3A8A` |
| `risk-amber` | **Risk & Yield Amber** | `#FFFBEB` | `#FFFFFF` | `#451A03` → `#78350F` | `#FFFFFF` / `#FDE68A` | `#D97706`, `#F59E0B`, `#B45309`, `#78350F` |
| `nordic-glacier` | **Nordic Glacier & Frost** | `#F4F8FC` | `#FFFFFF` | `#0F2744` → `#1A365D` | `#FFFFFF` / `#BEE3F8` | `#2B6CB0`, `#3182CE`, `#4299E1`, `#1A365D` |
| `petrol-teal` | **Petrol Blue & Teal** | `#F0FDFA` | `#FFFFFF` | `#082F3B` → `#164E63` | `#FFFFFF` / `#67E8F9` | `#0E7490`, `#0891B2`, `#06B6D4`, `#155E75` |
| `slate-steel-light` | **Slate Steel Light** | `#FFFFFF` | `#F8FAFC` | `#0F172A` → `#1E293B` | `#FFFFFF` / `#CBD5E1` | `#334155`, `#475569`, `#64748B`, `#1E293B` |

### 🌙 9 Paletas con Fondo Oscuro (`themeMode: "dark"`)

| ID | Nombre | Fondo (`--color-bg`) | Card (`--color-surface`) | Cabecera Oscura (`--color-header-gradient`) | Texto Cabecera (`headerText` / `headerSubtext`) | Series Principales (`chartColors[0..3]`) |
|---|---|:---:|:---:|:---:|:---:|:---|
| `comite-negocios-dark` | **Comité de Negocios Dark** | `#1C202B` | `#262B3A` | `#262B3A` → `#1C202B` | `#FFFFFF` / `#C6D2E0` | `#6B89BA`, `#89A0C2`, `#9497A0`, `#ABC0DC` |
| `rico-alimentos-dark` | **Rico Alimentos Dark** | `#1A2232` | `#273147` | `#273147` → `#1A2232` | `#FFFFFF` / `#EAD084` | `#DCB258`, `#6286A8`, `#DE9F56`, `#819FB9` |
| `bloomberg-dark` | **Terminal Dark Titanium** | `#0B0F19` | `#141C2E` | `#141C2E` → `#0B0F19` | `#FFFFFF` / `#FBBF24` | `#FBBF24`, `#38BDF8`, `#34D399`, `#FB923C` |
| `defi-violet` | **Modern DeFi Violet** | `#120D29` | `#1D163F` | `#1D163F` → `#120D29` | `#FFFFFF` / `#C7D2FE` | `#8B5CF6`, `#A78BFA`, `#6366F1`, `#C084FC` |
| `executive-crimson` | **Private Equity Crimson** | `#1E020A` | `#2E0511` | `#2E0511` → `#1E020A` | `#FFFFFF` / `#FECDD3` | `#E11D48`, `#FB7185`, `#BE123C`, `#FDA4AF` |
| `deep-oceanic` | **Deep Oceanic Enterprise** | `#030E1F` | `#081A36` | `#081A36` → `#030E1F` | `#FFFFFF` / `#B3D6FF` | `#1E6FD9`, `#56A1F8`, `#0F3874`, `#80BAFF` |
| `cyber-electric` | **Cyber Electric Blue** | `#040F24` | `#091A3D` | `#091A3D` → `#040F24` | `#FFFFFF` / `#93C5FD` | `#2563EB`, `#60A5FA`, `#1D4ED8`, `#93C5FD` |
| `slate-steel` | **Slate Steel & Aeronaval** | `#0A0F19` | `#131C2D` | `#131C2D` → `#0A0F19` | `#FFFFFF` / `#CBD5E1` | `#475569`, `#94A3B8`, `#334155`, `#CBD5E1` |
| `midnight-oled` | **Midnight Sapphire OLED** | `#010E14` | `#031A26` | `#031A26` → `#010E14` | `#FFFFFF` / `#7DD3FC` | `#0369A1`, `#38BDF8`, `#0284C7`, `#7DD3FC` |

---

## 5. Plantilla Base CSS (`:root`) Lista para Copiar

```css
:root {
  /* Superficies del Dashboard */
  --color-bg: #F2F4F8;
  --color-surface: #FFFFFF;
  --color-border: #E2E8F0;

  /* Regla General Cabecera Dashboard: Siempre Fondo Oscuro de la Paleta + Texto Blanco/Claro */
  --color-header-bg: #38353B;
  --color-header-gradient: linear-gradient(135deg, #38353B 0%, #434B57 100%);
  --color-header-text: #FFFFFF;
  --color-header-subtext: #E2D5B5;

  /* Tipografía General */
  --color-heading: #38353B;
  --color-text: #4A474C;
  --color-text-muted: #787479;

  /* Colores de Acento y Series Neutras */
  --color-primary: #BAA063;
  --color-secondary: #7A828E;
  --color-accent: #BAA063;

  /* 8 Colores para Gráficos (Tonos medios suaves sin contrastes bruscos) */
  --chart-color-1: #BAA063;
  --chart-color-2: #7A828E;
  --chart-color-3: #948E88;
  --chart-color-4: #A89F91;
  --chart-color-5: #878994;
  --chart-color-6: #C4B282;
  --chart-color-7: #B5B2AA;
  --chart-color-8: #6B727D;
}

/* Aplicación de la Regla de Cabecera */
.dashboard-header-banner {
  background: var(--color-header-gradient, var(--color-header-bg));
  color: var(--color-header-text);
  border: 1px solid rgba(255, 255, 255, 0.12);
}

.dashboard-header-banner h1,
.dashboard-header-banner h2,
.dashboard-header-banner .header-title {
  color: var(--color-header-text);
}

.dashboard-header-banner .header-subtitle,
.dashboard-header-banner .header-badge {
  color: var(--color-header-subtext);
}
```

