# Tinka Predictor 🎯

Analizador estadístico para La Tinka (Peru) — 53 bolillas.  
Motor de análisis con Factor Caos v4 · Regla anti-3-consecutivos · 102 sorteos históricos.

---

## ¿Qué hace?

- Analiza **102 sorteos históricos** para calcular frecuencia, presión de ausencia y ciclo promedio de cada número.
- Genera series de **6 números** usando un modelo estadístico multicritério.
- **Factor Caos v4**: desplaza 1 ó 2 bolillas hasta ±2 casillas respecto al valor estadístico.
- **Regla anti-consecutivos**: ninguna serie puede contener 3 números seguidos.
- Permite **evaluar** series guardadas contra resultados reales.
- Funciona **100% en el navegador** — sin servidor, sin base de datos, sin instalación.

---

## Estructura del proyecto

```
tinka-predictor/
└── index.html    ← toda la app en un solo archivo
└── README.md     ← este archivo
```

---

## Cómo subir a GitHub

### Paso 1 — Crear repositorio

1. Entra a [github.com](https://github.com) e inicia sesión.
2. Haz clic en **"New repository"** (botón verde).
3. Nombre sugerido: `tinka-predictor`
4. Márcalo como **Public** (para poder usar GitHub Pages gratis).
5. **NO** marques "Add README" (ya lo tienes).
6. Haz clic en **"Create repository"**.

### Paso 2 — Subir los archivos

#### Opción A — Desde el navegador (sin instalar nada)

1. En la página del repositorio vacío, haz clic en **"uploading an existing file"**.
2. Arrastra `index.html` y `README.md` al área de carga.
3. Escribe un mensaje de commit: `Primer commit — Tinka Predictor v4`
4. Haz clic en **"Commit changes"**.

#### Opción B — Con Git desde terminal

```bash
# Clona el repo vacío que acabas de crear
git clone https://github.com/TU_USUARIO/tinka-predictor.git
cd tinka-predictor

# Copia los archivos descargados al directorio
cp /ruta/a/index.html .
cp /ruta/a/README.md .

# Sube al repositorio
git add .
git commit -m "Primer commit — Tinka Predictor v4"
git push origin main
```

---

## Cómo activar GitHub Pages (para acceder por URL)

1. En tu repositorio, ve a **Settings** (pestaña superior).
2. En el menú lateral izquierdo, haz clic en **Pages**.
3. En **"Source"**, selecciona:
   - Branch: `main`
   - Folder: `/ (root)`
4. Haz clic en **Save**.
5. En 1-2 minutos tu app estará disponible en:

```
https://TU_USUARIO.github.io/tinka-predictor/
```

---

## Cómo actualizar los datos históricos

Cuando tengas un nuevo sorteo real, abre `index.html` con cualquier editor de texto y busca la sección:

```javascript
const HIST = [
  ["2026-04-15",[6,24,31,32,46,51]],
  ["2026-04-08",[12,14,34,38,42,49]],
  ...
```

Agrega el nuevo sorteo al **inicio** del array (el más reciente primero):

```javascript
const HIST = [
  ["2026-04-19",[N1,N2,N3,N4,N5,N6]],  // ← nuevo sorteo aquí
  ["2026-04-15",[6,24,31,32,46,51]],
  ...
```

Luego sube el archivo actualizado a GitHub repitiendo el paso de carga.

---

## Cómo usar la aplicación

### Pestaña "Generar"

1. Elige el **nivel de caos**:
   - **Sin caos**: 6 números estadísticos puros.
   - **Caos leve**: 1 bolilla desplazada ±1 ó 2 posiciones.
   - **Caos fuerte**: 2 bolillas desplazadas ±1 ó 2 posiciones.
2. Haz clic en **"Generar serie"** o **"3 variantes"**.
3. Cada serie muestra el origen de cada número (`stat` o `caos +1/-2`) y confirma que no tiene tríos consecutivos.
4. Haz clic en **"Guardar"** para conservar la serie y poder evaluarla.

### Pestaña "Estadísticas"

Cuatro vistas:
- **Frecuencia**: cuántas veces ha salido cada número en el histórico.
- **Presión**: ratio ausencia ÷ ciclo promedio (mayor ratio = más atrasado).
- **Rangos**: distribución histórica por cuartiles (1-13, 14-26, 27-39, 40-53).
- **Tendencia reciente**: números más activos en los últimos 15 sorteos.

### Pestaña "Evaluar"

1. Ingresa los 6 números del sorteo real y la fecha.
2. Haz clic en **"Evaluar"**.
3. El sistema compara contra todas tus series guardadas y muestra aciertos.

### Pestaña "Mis series"

Lista de todas las series guardadas. Puedes borrarlas individualmente o todas a la vez.

---

## Factor Caos — explicación técnica

El modelo estadístico calcula un **score** para cada número:

```
score(n) = frecuencia × 0.4 + ratio_ausencia × 9 + (frecuencia/24) × 5
```

donde `ratio_ausencia = sorteos_sin_aparecer ÷ ciclo_promedio`.

Los 6 números con mayor score forman la base. El Factor Caos **desplaza** las bolillas de menor score:

- El desplazamiento es aleatorio: +1, +2, -1 ó -2 posiciones.
- Si el desplazamiento crea un duplicado, se intenta la dirección opuesta.
- Si el desplazamiento crearía 3 números consecutivos, se cancela.
- La regla anti-consecutivos también se aplica sobre la base estadística pura.

---

## Aviso importante

> Este analizador es una herramienta de exploración estadística.  
> La Tinka es un sorteo de azar puro. Ningún análisis puede predecir resultados.  
> Juega con responsabilidad.

---

## Licencia

MIT — libre para usar, modificar y distribuir.
