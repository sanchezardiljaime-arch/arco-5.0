# Arco 5.0

![Arco 5.0](media/arco_portada.png)

**Primero mira. Después suelda.**

Arco 5.0 es un brazo robótico de soldadura MIG guiado por visión e inteligencia artificial. Escanea cada pieza antes de tocarla, calcula su propio plan y no enciende el arco hasta que una IA supervisora y el soldador dan el visto bueno. Cada pieza es nueva, y la trata como tal.

Presentado en la final de **SMART Industry 5.0 Dual** (CEEIC e Info Región de Murcia), celebrada en Metalmecánicas Herjimar en noviembre de 2026, como respuesta al reto *«La fábrica autónoma, segura y humana 5.0»*.

---

## El problema

Soldar es duro, y cada vez hay menos soldadores.

| | |
|---|---|
| **2–8 h** | para programar un robot clásico, punto a punto, cada vez que cambia la pieza |
| **350.000** | puestos a cubrir en los próximos años en el sector del metal (Confemetal) |
| **Nº 1** | los soldadores, el perfil más difícil de cubrir en la industria española (Randstad) |

En los talleres que sueldan algo distinto cada semana, lo que de verdad cuesta no es soldar: **es preparar la máquina para cada pieza nueva**. En lotes cortos, programar un robot cuesta más que soldar a mano.

## La idea

> Un robot programado sabe soldar una pieza. **Arco 5.0 sabe soldar la siguiente.**

| Robot programado | Arco 5.0 |
|---|---|
| ✕ Repite lo que le enseñaron | ✓ Mira antes de actuar |
| ✕ Da por hecho que la pieza está donde la dejaron | ✓ Acepta la pieza tal como llega |
| ✕ Cada cambio empieza desde cero | ✓ Cada cambio es solo otro escaneo |
| ✕ Depende de quien lo programó | ✓ Deja la última palabra al soldador |

El oficio se queda: el soldador prepara la pieza, valida el plan y supervisa. Su experiencia no se sustituye, se multiplica.

## Cómo funciona

**Ve. Planifica. Revisa. Suelda.**

1. **Escanea.** Una cámara y un láser de línea leen el perfil de la junta a lo largo de toda la pieza.
2. **Planifica.** Ajusta el cordón y calcula la trayectoria del brazo.
3. **Revisa con IA.** Una IA compara imagen y datos y responde **OK**, **DUDA** o **NO**.
4. **Pase en vacío.** El brazo recorre el cordón unos milímetros por encima, sin arco.
5. **Suelda.** Con el visto bueno del soldador, activa el gatillo solo durante el cordón.

> **La regla: sin OK no hay arco.**

<p align="center">
  <img src="media/arco_brazo.png" width="60%" alt="Arco 5.0: brazo robótico de soldadura MIG con pistola, actuador del gatillo y láser" />
</p>

### Así ve la junta

El láser dibuja una línea sobre la pieza, la cámara la mira desde otro ángulo y, donde la línea se quiebra, está la junta. Todo protegido de las salpicaduras tras un visor transparente.

<p align="center">
  <img src="media/arco_cabezal.jpg" width="32%" alt="Pistola, actuador del gatillo, cámara y láser" />
  <img src="media/arco_laser.jpg" width="32%" alt="El láser atraviesa el protector transparente" />
  <img src="media/arco_camara_laser.jpg" width="32%" alt="Cámara y láser junto a la pistola" />
</p>

| Precisión | |
|---|---|
| **0,19 mm** | error RMS de la calibración del láser, 2,6× mejor que el objetivo de ±0,5 mm |
| **≈ 2 min** | de pieza nueva a plan de soldadura |
| **3 ejes** | cadera, hombro y codo, con firmware propio |
| **+30** | piezas diseñadas e impresas en 3D |

## En acción

<p align="center">
  <img src="media/arco_pase_vacio.gif" width="320" alt="Pase en vacío sobre la junta en V" />
</p>

**Junta en V:** [escaneo con láser](media/arco_v_escaneo.mp4) · [lo que ve la interfaz](media/arco_v_interfaz_escaneo.mp4) · [pase en vacío](media/arco_v_pase_vacio.mp4)

**Junta en T:** [la junta](media/arco_t_junta.mp4) · [escaneo](media/arco_t_escaneo.mp4) · [pase en vacío](media/arco_t_pase_vacio.mp4) · [plan y revisión](media/arco_t_interfaz.mp4)

**Supervisión con IA:** [la IA responde DUDA y frena el proceso](media/arco_ia_duda.mp4)

La misma máquina, sin reprogramarla: otra pieza, otro cordón.

## Diseñado y construido por nosotros

Estructura, engranajes, soportes y actuadores diseñados e impresos en 3D, calibrados y probados en nuestro propio taller.

<p align="center">
  <img src="media/arco_pieza_sector.png" width="19%" alt="Sector dentado" />
  <img src="media/arco_pieza_corona.png" width="19%" alt="Corona de la cadera" />
  <img src="media/arco_pieza_gatillo.png" width="19%" alt="Actuador del gatillo" />
  <img src="media/arco_pieza_soporte_laser.png" width="19%" alt="Soporte del láser" />
  <img src="media/arco_pieza_soporte_motor.png" width="19%" alt="Soporte de motor" />
</p>

<p align="center">
  <img src="media/arco_estructura.jpg" width="32%" alt="Estructura impresa en 3D" />
  <img src="media/arco_calibracion.jpg" width="32%" alt="Calibración del láser" />
  <img src="media/arco_prototipo.jpg" width="32%" alt="Primer prototipo" />
</p>

## Cuatro tecnologías 5.0

- **Robótica.** Brazo de 3 ejes con transmisión propia y firmware propio.
- **Big Data + IA.** Visión 3D con láser, planificación automática y una IA que valida cada plan y cada cordón.
- **Impresión 3D.** Más de 30 piezas propias: cuando algo se rompe, se vuelve a imprimir.
- **Ciberseguridad.** Control local sin red y trazabilidad de cada orden.

## Cada cordón deja su expediente

Antes, durante y después de soldar se registra todo: el perfil de la junta y el plan, cada orden al brazo y la imagen y el veredicto final de la IA. Un expediente por pieza, preparado para integrarse con **TRAZA**, nuestro sistema de trazabilidad, y base del mantenimiento predictivo.

## Impacto

- **Económico.** Desaparecen las horas de programación: automatizar lotes cortos deja de ser caro.
- **Social.** Menos humo, arco y lesiones, y un oficio con más valor: supervisar celdas robotizadas.
- **Ambiental.** Menos retrabajo y chatarra, y repuestos impresos en el propio taller.

## Hacia dónde vamos

| Estado | |
|---|---|
| Hecho | Junta en V y junta en T: escaneo, plan, revisión con IA y pase en vacío |
| Siguiente | Más uniones: ángulo, solape y a tope, con el mismo método |
| Después | Una flota de celdas que comparte datos y calibraciones |

Naval, ferroviario, estructura metálica y defensa: cualquier taller que suelde.

> **La máquina suelda. La persona decide.**

---

Proyecto desarrollado por **Jaime Sánchez Ardil** junto a su hermano. Estudiante del Doble Grado en Ingeniería Mecánica e Ingeniería en Diseño Industrial de la Universidad Politécnica de Cartagena.

> Este repositorio es un escaparate del proyecto. El código, el firmware y los diseños de Arco 5.0 no son públicos.
