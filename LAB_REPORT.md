# Laboratorio 3 — Matrix build enterprise

## Momento recomendado
Después del Día 4.

## Objetivos
Practicar y dominar las siguientes directivas clave de GitHub Actions:
* **strategy**
* **matrix**
* **include/exclude**
* **fail-fast**
* **concurrency**
* **job summaries**

---

## Escenario
Una empresa de software empresarial soporta múltiples plataformas de sistemas operativos y versiones de runtime. El pipeline de CI/CD debe validar de forma automatizada y eficiente el código bajo las siguientes condiciones:
* **Sistemas Operativos**: Ubuntu (`ubuntu-latest`) y Windows (`windows-latest`).
* **Versiones de Node.js**: Dos versiones activas del runtime (`18` y `20`).
* **Configuraciones de Entorno**: Diferentes modos de compilación (`debug` y `release`).

---

## Requisitos

### Preparar el entorno
Para preparar tu entorno local y comenzar el desarrollo:
1. Abre tu editor **VS Code** en la raíz de tu repositorio local (`Prac03Actions`).
2. Abre la terminal integrada de VS Code y ejecuta los siguientes comandos para crear la estructura de carpetas necesaria y el archivo YAML:
   ```bash
   # Crear la estructura de carpetas para los flujos de trabajo de GitHub
   mkdir -p .github/workflows
   
   # Crear el archivo YAML de configuración
   touch .github/workflows/matrix-build.yml
   ```
3. A continuación, abre el archivo `.github/workflows/matrix-build.yml` y pega el siguiente código YAML, diseñado bajo estándares enterprise:

```yaml
name: Matrix Build Enterprise

on:
  push:
    branches: [ main, master ]
  pull_request:
    branches: [ main, master ]

# Parte 4 — Concurrency
# Evita ejecuciones redundantes en la misma rama y la acumulación de pipelines obsoletos
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  validate-matrix:
    name: Build (${{ matrix.os }} | Node ${{ matrix.node-version }} | ${{ matrix.mode }})
    runs-on: ${{ matrix.os }}
    
    # Parte 1 — Matrix
    strategy:
      fail-fast: false # Permite que continúen los demás jobs aunque uno falle para analizar todos los resultados
      matrix:
        os: [ubuntu-latest, windows-latest]
        node-version: [18, 20]
        mode: [debug, release]
        
        # Parte 2 — Exclusiones
        # Excluir combinaciones incompatibles o configuraciones innecesarias
        exclude:
          - os: windows-latest
            node-version: 18
            mode: debug # Excluimos Node 18 Debug en Windows por considerarse incompatible/innecesaria
            
        # Parte 3 — Includes
        # Añadir configuración especial de producción y variables adicionales
        include:
          # Variable especial de entorno para el job de producción en Ubuntu
          - os: ubuntu-latest
            node-version: 20
            mode: release
            deploy-env: production-critical
            is-production: true
          
          # Añadir una combinación completamente nueva para validar compilación en macOS
          - os: macos-latest
            node-version: 20
            mode: release
            deploy-env: macos-enterprise
            is-production: false

    steps:
      - name: Checkout del repositorio
        uses: actions/checkout@v4

      - name: Configurar Node.js (${{ matrix.node-version }})
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}

      - name: Mostrar Información de Inicio
        run: |
          echo "=== Iniciando validación ==="
          echo "Sistema Operativo: ${{ matrix.os }}"
          echo "Versión de Node: ${{ matrix.node-version }}"
          echo "Modo: ${{ matrix.mode }}"
          echo "Entorno de Despliegue: ${{ matrix.deploy-env || 'N/A' }}"
          echo "Es Producción?: ${{ matrix.is-production || 'false' }}"

      - name: Instalar Dependencias (Simulado)
        run: |
          echo "Instalando dependencias en modo ${{ matrix.mode }}..."
          
      - name: Ejecutar Compilación y Pruebas (Simulado)
        id: build_step
        shell: bash
        run: |
          START_TIME=$(date +%s)
          echo "start_time=$START_TIME" >> "$GITHUB_OUTPUT"
          
          echo "Compilando proyecto..."
          if [ "${{ matrix.mode }}" = "release" ]; then
            echo "Optimizando bundles para producción..."
          else
            echo "Incluyendo mapas de fuentes (Source Maps) para Debug..."
          fi
          
          echo "Ejecutando pruebas unitarias..."
          sleep 2
          echo "Pruebas finalizadas con éxito."

      # Parte 5 — Job summary
      # Generar un resumen markdown dinámico que incluya la configuración, el resultado y el tiempo estimado
      - name: Generar Resumen del Job (Job Summary)
        if: always()
        shell: bash
        run: |
          # Calcular tiempo transcurrido aproximado
          START=${{ steps.build_step.outputs.start_time || 0 }}
          if [ "$START" -ne 0 ]; then
            END=$(date +%s)
            DURATION=$((END - START))
          else
            DURATION=2
          fi
          
          STATUS="✅ ÉXITO"
          if [ "${{ job.status }}" != "success" ]; then
            STATUS="❌ ERROR"
          fi
          
          # Construir e inyectar el Job Summary
          echo "## 📊 Reporte de Ejecución: ${{ matrix.os }}" >> "$GITHUB_STEP_SUMMARY"
          echo "" >> "$GITHUB_STEP_SUMMARY"
          echo "### ⚙️ Configuración Ejecutada" >> "$GITHUB_STEP_SUMMARY"
          echo "| Propiedad | Valor |" >> "$GITHUB_STEP_SUMMARY"
          echo "| :--- | :--- |" >> "$GITHUB_STEP_SUMMARY"
          echo "| **Sistema Operativo** | \`${{ matrix.os }}\` |" >> "$GITHUB_STEP_SUMMARY"
          echo "| **Versión de Node** | \`v${{ matrix.node-version }}\` |" >> "$GITHUB_STEP_SUMMARY"
          echo "| **Modo de Compilación** | \`${{ matrix.mode }}\` |" >> "$GITHUB_STEP_SUMMARY"
          echo "| **Entorno Especial** | \`${{ matrix.deploy-env || 'Estándar' }}\` |" >> "$GITHUB_STEP_SUMMARY"
          echo "| **¿Es Producción?** | \`${{ matrix.is-production || 'false' }}\` |" >> "$GITHUB_STEP_SUMMARY"
          echo "" >> "$GITHUB_STEP_SUMMARY"
          echo "### 📝 Resumen del Estado" >> "$GITHUB_STEP_SUMMARY"
          echo "- **Resultado del Job**: $STATUS" >> "$GITHUB_STEP_SUMMARY"
          echo "- **Tiempo Estimado de Compilación**: \`${DURATION} segundos\`" >> "$GITHUB_STEP_SUMMARY"
          echo "- **Ejecutado por**: \`${{ github.actor }}\`" >> "$GITHUB_STEP_SUMMARY"
          echo "- **Rama / Ref**: \`${{ github.ref_name }}\`" >> "$GITHUB_STEP_SUMMARY"
          echo "" >> "$GITHUB_STEP_SUMMARY"
          echo "---" >> "$GITHUB_STEP_SUMMARY"
          echo "*Reporte dinámico generado automáticamente por GitHub Actions matrix.*" >> "$GITHUB_STEP_SUMMARY"
```

---

### Parte 1 — Matrix
La matriz de ejecución se ha diseñado en el bloque `strategy.matrix` combinando de manera automática y paralela los tres ejes clave:
* `os`: `[ubuntu-latest, windows-latest]`
* `node-version`: `[18, 20]`
* `mode`: `[debug, release]`

Esto genera dinámicamente un conjunto de jobs paralelos cruzados (producto cartesiano de todos los valores), lo que maximiza la cobertura de validación multiplataforma. Además, hemos añadido `fail-fast: false`, de manera que si un job falla, el resto continúa ejecutándose hasta finalizar. Esto nos evita abortar ejecuciones válidas por un fallo puntual e independiente.

---

### Parte 2 — Exclusiones
Para optimizar recursos y evitar combinaciones redundantes o incompatibles, hemos implementado el bloque `exclude`:
```yaml
exclude:
  - os: windows-latest
    node-version: 18
    mode: debug
```
**Razón de exclusión**: En entornos empresariales, no es necesario validar entornos locales heredados de desarrollo (`debug`) basados en versiones anteriores de Node (`18`) en el sistema operativo Windows, ya que los desarrolladores usan principalmente entornos Linux en la nube o versiones estables de producción en Windows. Esto reduce los costes de minutos de ejecución de GitHub Actions.

---

### Parte 3 — Includes
Hemos aprovechado la potencia de `include` para cumplir dos objetivos empresariales avanzados:
1. **Añadir variables a combinaciones existentes**:
   ```yaml
   - os: ubuntu-latest
     node-version: 20
     mode: release
     deploy-env: production-critical
     is-production: true
   ```
   *Razón*: Añadimos parámetros especiales (`deploy-env` e `is-production`) a nuestro job principal de producción para que las tareas subsiguientes conozcan el nivel de criticidad.
2. **Inyectar una plataforma completamente nueva independiente de la matriz base**:
   ```yaml
   - os: macos-latest
     node-version: 20
     mode: release
     deploy-env: macos-enterprise
     is-production: false
   ```
   *Razón*: Validamos que nuestro paquete compile correctamente bajo arquitecturas de Apple Silicon (macOS) en su última versión release sin tener que multiplicar exponencialmente toda la matriz base para macOS.

---

### Parte 4 — Concurrency
Para evitar que varias confirmaciones seguidas en una misma rama acumulen ejecuciones obsoletas y consuman minutos de runner innecesariamente, configuramos el bloque `concurrency` a nivel global del flujo de trabajo:
```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```
* **Group**: Agrupa ejecuciones por nombre del workflow y la rama/ref activa.
* **Cancel In-Progress**: Si realizas un nuevo push mientras un pipeline anterior sigue ejecutándose en la misma rama, GitHub cancelará de inmediato la ejecución anterior y comenzará la nueva, ahorrando una enorme cantidad de tiempo de computación.

---

### Parte 5 — Job summary
En el último paso de cada job, inyectamos información dinámica usando Markdown directamente en el archivo apuntado por la variable de entorno `$GITHUB_STEP_SUMMARY`.
El script calcula automáticamente el tiempo que tardó el paso simulado de compilación y pruebas y genera una tabla con un formato profesional que detalla el Sistema Operativo, Versión de Node, Modo, Variables de Inclusión, Estado del Job (Éxito/Error) y tiempo total de compilación.

---

## Restricciones
* **Sin Jobs Manuales**: No se crearon bloques de jobs manuales como `build-ubuntu` o `build-windows`. Toda la parametrización y generación proviene exclusivamente del motor de `matrix` de GitHub Actions.
* **Dinámico**: El Job Summary se genera en base a variables de entorno dinámicas nativas (`${{ matrix.os }}`, `${{ github.actor }}`, etc.), garantizando que cada uno de los jobs reporte información precisa.

---

## Entregables

### 1. Pipeline matrix funcional
El código completo del pipeline ha quedado guardado en tu repositorio en la ruta:
[.github/workflows/matrix-build.yml](file:///.github/workflows/matrix-build.yml)

### 2. Explicación del número total de jobs
Hagamos el desglose matemático preciso de cuántos jobs ejecuta este pipeline:

1. **Producto Cartesiano Base (Matriz)**:
   * Sistemas operativos: $2$ (`ubuntu-latest`, `windows-latest`)
   * Versiones de Node: $2$ (`18`, `20`)
   * Modos de entorno: $2$ (`debug`, `release`)
   * **Total Base**: $2 \times 2 \times 2 = 8$ combinaciones de jobs.

2. **Exclusiones (`exclude`)**:
   * Excluimos exactamente $1$ combinación: Windows + Node 18 + Debug.
   * **Subtotal tras exclusión**: $8 - 1 = 7$ jobs.

3. **Inclusiones (`include`)**:
   * Modificamos una combinación existente (Ubuntu + Node 20 + Release) añadiéndole variables específicas. *Esto no suma nuevos jobs*.
   * Añadimos una combinación totalmente nueva a la matriz (macOS-latest + Node 20 + Release). *Esto añade exactamente 1 job*.
   * **Total Final**: $7 + 1 = 8$ jobs en total.

---

### 3. Capturas del summary generado

> [!TIP]
> A continuación, tienes las guías exactas con las rutas de clic que debes seguir en la interfaz de GitHub para tomar las capturas necesarias y colocarlas en tu reporte.

#### 📸 Captura 1: Visualización del Pipeline y sus 8 Jobs en paralelo
* **Dónde ir**: 
  1. Ve a la página principal de tu repositorio en GitHub: `https://github.com/JuanPabloSp/Prac03Actions`.
  2. Haz clic en la pestaña superior **Actions**.
  3. Haz clic en la última ejecución de tu flujo de trabajo llamada **Matrix Build Enterprise**.
  4. En la parte izquierda o central verás el gráfico de árbol con los **8 jobs individuales** corriendo en paralelo.
* **Qué capturar**: Captura toda la pantalla que muestre los 8 nombres de jobs de la matriz expandida:
  * `Build (ubuntu-latest | Node 18 | debug)`
  * `Build (ubuntu-latest | Node 18 | release)`
  * `Build (ubuntu-latest | Node 20 | debug)`
  * `Build (ubuntu-latest | Node 20 | release)`
  * `Build (windows-latest | Node 18 | release)`
  * `Build (windows-latest | Node 20 | debug)`
  * `Build (windows-latest | Node 20 | release)`
  * `Build (macos-latest | Node 20 | release)`
* **Pega tu captura aquí**:
  * *[Inserta aquí tu captura del árbol de ejecución]*

#### 📸 Captura 2: Resumen del Trabajo (Job Summary) dinámico en Markdown
* **Dónde ir**:
  1. Permanece en la página de resumen de la ejecución de tu flujo de trabajo en la pestaña **Actions**.
  2. Haz clic sobre cualquiera de los jobs terminados en la lista lateral izquierda (por ejemplo, el job de producción `Build (ubuntu-latest | Node 20 | release)`).
  3. Una vez dentro de la vista de logs del job, haz clic en el botón superior izquierdo que dice **Summary** (Resumen de ejecución con icono de gráfico de barras).
  4. En la parte inferior de la pantalla verás el reporte renderizado en un formato Markdown premium con la tabla de configuración y el estado.
* **Qué capturar**: Captura el reporte completo renderizado con la tabla de **"Reporte de Ejecución"** y el **"Resumen del Estado"**.
* **Pega tu captura aquí**:
  * *[Inserta aquí tu captura del Job Summary renderizado]*

---

## Dificultades esperadas y cómo se resolvieron
1. **Variables matrix**: Se referenciaron correctamente usando la sintaxis `${{ matrix.variable }}` en las cadenas de texto y en las condicionales del paso del summary.
2. **Include / Exclude**: Se comprendió que `exclude` elimina combinaciones específicas del producto cartesiano base y que `include` sirve tanto para enriquecer registros existentes de la matriz como para inyectar combinaciones de infraestructura completamente asimétricas (como se hizo con `macos-latest`).
3. **Referencias dinámicas**: Se utilizó `$GITHUB_STEP_SUMMARY` mediante redireccionamientos seguros (`>>`) con sintaxis compatible multi-runner para inyectar código Markdown válido en tiempo de ejecución.
4. **Resumen markdown mal formateado**: Se estructuró una tabla HGFM (GitHub Flavored Markdown) limpia con alineación explícita para evitar errores visuales en la interfaz del runner.
