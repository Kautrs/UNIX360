# 🟪 RUMPGESTKERLAGT // UNIX-360 · REFORMA CALENDÁRICA DETERMINISTA

> **PROTOCOLO DE CANON ABIERTO (CC0 — DOMINIO PÚBLICO):**  
> *Base histórica fija de Rumptkgest (1890–1929); libre expansión a partir de 1930. Código y arquitectura temporal liberados bajo Dominio Público (CC0 1.0).*

## 🧭 Propósito Ideológico y Técnico (Tiempo como Geometría de Cero Error)
**«La aritmética humana debe ser exacta; la órbita terrestre debe medirse por separado.»**  
Impuesto originalmente en el Año Cero (1900) tras abolir el calendario gregoriano y actualizado como estándar computacional continuo anclado al **Epoch Unix (1970)**, **UNIX-360** elimina las anomalías históricas (meses irregulares de 28/30/31 días y años bisiestos). Divide el tiempo civil en **12 bloques simétricos de 30 días (`360°`)** con décadas laborales equilibradas (`3 - ½ - 3 - 3`), desacoplando la contabilidad cotidiana de la posición orbital real de la Tierra ($\lambda$).

* **Suite Interactiva en Vivo:** [https://kautrs.github.io/UNIX360/](https://kautrs.github.io/UNIX360/)
* **Folio de Referencia:** `DOC-MET-01.0` · Estándar de Ingeniería de Cero Error.

---


## 1. Tesis Central

Los sistemas calendáricos civiles tradicionales (como el gregoriano) intentan forzar una sincronía artificial entre el conteo de días enteros y la traslación terrestre ($\approx 365.2422$ días). Esto introduce irregularidades estructurales (meses de 28, 30 y 31 días, años bisiestos y semanas desfasadas) que generan fricción computacional, financiera y logística.

**UNIX-360** propone una solución definitiva:
1. **Anclaje Universal:** Adoptar el tiempo Unix (`86,400` segundos exactos por día) como base única de medición, estableciendo el *Epoch* (`0`) como el inicio del **Ciclo 0** (Año Cero Computacional).
2. **Aritmética Civil Regular ($12 \times 30 = 360$):** Estructurar el ciclo civil en **12 bloques constantes de 30 días** (3 décadas de 10 días cada una), eliminando días intercalares y anomalías de calendario.
3. **Desacoplamiento Astronómico:** Separar el tiempo civil de las efemérides celestes. La posición orbital real de la Tierra se calcula de forma independiente y en tiempo real mediante su **longitud eclíptica solar ($\lambda$)**, preservando la precisión científica sin deformar la estructura del calendario.

---

## 2. Arquitectura del PMV (Suite Unificada)

El prototipo consolidado en un único archivo autocontenido (`index.html`) integra tres niveles de abstracción sincronizados al segundo sobre el mismo motor matemático, alternables mediante un selector de vista:

| Vista | Identificador | Propósito y Nivel de Abstracción |
| :--- | :--- | :--- |
| **1. Minimalista** | `C360` | Notación canónica de alta densidad (`C[Ciclo].[Mes].[Día]`) acompañada de la longitud eclíptica ($\lambda$) y el radio vector Tierra-Sol en Unidades Astronómicas ($\text{UA}$). Diseñada para registros, contratos y sistemas. |
| **2. Geométrica** | `UNIX-360 OS` | Representación circular de $360^\circ$ ($1\text{ día} = 1^\circ$). Traduce las décadas en bloques operativos regulares ($3\text{ trabajo} + 0.5\text{ pausa} + 3\text{ trabajo} + 3\text{ descanso}$) y muestra la regla de sincronización de 72 ciclos. |
| **3. Analítica** | `Calendario 12/360` | Matriz completa de $12 \times 30$ días. Permite auditar el desplazamiento natural de los solsticios ($\♋, \♑$), equinoccios ($\♈, \♎$), perihelio ($\text{P}$) y afelio ($\text{A}$) a razón de $\approx 5.2422\text{ días/ciclo}$. |

---

## 3. Especificación Matemática

### A. Capa Civil Determinista
Dado un instante $t$ expresado en milisegundos Unix:

$$D = \left\lfloor \frac{t}{86,400,000} \right\rfloor$$

* **Ciclo Unix ($C$):** $\left\lfloor \frac{D}{360} \right\rfloor$
* **Grado / Día del Ciclo ($k$):** $D \pmod{360} \in [0, 359]$
* **Mes ($M$):** $\left\lfloor \frac{k}{30} \right\rfloor + 1 \in [1, 12]$ *(Unario a Duodenario)*
* **Día del Mes ($d$):** $(k \pmod{30}) + 1 \in [1, 30]$

### B. Capa Orbital Independiente
Para evitar aproximaciones lineales sobre una órbita elíptica (Segunda Ley de Kepler), el sistema calcula la longitud eclíptica aparente del Sol ($\lambda$) referenciada a la época **J2000.0** ($d_{J2000} = \frac{t}{86,400,000} - 10957.5$):

$$g = (357.52911^\circ + 0.98560028^\circ \cdot d_{J2000}) \pmod{360^\circ}$$

$$q = (280.46646^\circ + 0.98564736^\circ \cdot d_{J2000}) \pmod{360^\circ}$$

$$\lambda = \left(q + 1.914602^\circ \sin g + 0.019993^\circ \sin 2g + 0.000289^\circ \sin 3g\right) \pmod{360^\circ}$$

*Nota metodológica: La longitud eclíptica $\lambda$ constituye el dato astronómico universal e invariante por hemisferio. Los instantes exactos de equinoccios y solsticios ($\lambda \in \{0^\circ, 90^\circ, 180^\circ, 270^\circ\}$) se resuelven mediante convergencia iterativa tipo Newton-Raphson.*

---

## 4. Despliegue y Uso

Este repositorio representa la síntesis final de múltiples iteraciones de diseño y modelado. No requiere compilación, servidores ni dependencias externas:

1. Descarga o clona este repositorio.
2. Abre `index.html` en cualquier navegador web moderno (o despliégalo directamente vía **GitHub Pages**).
3. Utiliza el botón flotante en la esquina inferior derecha (`Vista 1/3 · Minimalista ↻`) para alternar entre los tres modos de visualización.

---

## 5. Dominio Público y Adopción Abierta (CC0 1.0)

Para garantizar la máxima velocidad de adopción y eliminar cualquier barrera legal o institucional, tanto la especificación matemática de **UNIX-360** como esta implementación de referencia se liberan al **Dominio Público bajo la licencia CC0 1.0 Universal**. 

Cualquier desarrollador, institución o sistema puede implementar, traducir o integrar este estándar sin restricciones.

Para garantizar la máxima velocidad de adopción y eliminar cualquier barrera legal o institucional, tanto la especificación matemática de **UNIX-360** como esta implementación de referencia se liberan al **Dominio Público bajo la licencia CC0 1.0 Universal**.

La arquitectura teórica, los parámetros astronómicos y la dirección del sistema fueron diseñados por el autor, mientras que la implementación del código fue asistida mediante inteligencia artificial. Dado que los modelos de IA se nutren del conocimiento colectivo de la humanidad, el código resultante se devuelve íntegramente al dominio público sin reclamación de derechos de autor. El tiempo y las herramientas para medirlo pertenecen a todos.

