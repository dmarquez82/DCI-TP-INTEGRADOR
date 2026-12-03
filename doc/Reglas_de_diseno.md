# Reglas de diseño del PCB

Placa Carrier para ESP32-S3 DevKit — Rev A (11/2026)

Este documento resume las reglas configuradas en KiCad y de dónde sale cada valor.
El criterio general fue tomar como piso las **capacidades estándar de JLCPCB para 2 capas
con cobre de 1 oz**, y usar valores más holgados siempre que la placa lo permite,
pensando en el armado manual de los prototipos.

Dónde están en KiCad:

- **Archivo → Configuración de la placa → Restricciones**: mínimos globales.
- **Archivo → Configuración de la placa → Clases de red**: Default, Potencia y HV_220V.
- **Archivo → Configuración de la placa → Pistas y vías predefinidas**.
- **Archivo → Configuración de la placa → Reglas personalizadas**: archivo
  `Placa_Carrier_ESP32-S3-DEVKIT.kicad_dru` (220 V y serigrafía).

## 1. Fabricación de referencia

| Parámetro | Valor |
|---|---|
| Fabricante | JLCPCB |
| Capas | 2 (F.Cu y B.Cu) |
| Material | FR-4, 1,6 mm |
| Cobre | 1 oz (35 µm) en ambas caras |
| Terminación superficial | HASL sin plomo |
| Máscara | Verde, ambas caras |
| Serigrafía | Blanca, solo cara superior |
| Componentes | Solo cara superior (SMD + THT) |

## 2. Restricciones globales

| Regla | Valor configurado | Mínimo de JLCPCB (2 capas, 1 oz) | Criterio |
|---|---|---|---|
| Ancho mínimo de pista | 0,2 mm | 0,127 mm (5 mil) | Margen sobre el mínimo; facilita el retrabajo |
| Separación mínima (clearance) | 0,2 mm | 0,127 mm (5 mil) | Ídem |
| Diámetro mínimo de vía | 0,5 mm | 0,5 mm | Igual al mínimo; las vías usadas son de 0,6 mm o más |
| Agujero mínimo (vía / PTH) | 0,3 mm | 0,3 mm | Igual al mínimo |
| Anillo anular mínimo | 0,13 mm | 0,13 mm | Igual al mínimo; las vías de 0,6/0,3 tienen 0,15 mm |
| Agujero a agujero | 0,5 mm | 0,5 mm (redes distintas) | Igual al mínimo |
| Cobre a agujero | 0,25 mm | 0,254 mm (vía a pista) | Prácticamente igual |
| Cobre al borde de la placa | 0,5 mm | 0,2 mm | IPC-2222B 10.1.1: 0,4 mm + separación por tensión; se toma 0,5 mm |
| Expansión de máscara | 0,05 mm | 0,05 mm | Igual al valor del fabricante |
| Puente mínimo de máscara | 0,2 mm | 0,2 mm (máscara verde) | Igual al mínimo |

El margen de 0,5 mm al borde también está dibujado, como referencia visual, en la capa
**User.Drawings**. No se usa la capa *Margin* porque KiCad la trata como un borde más
de la placa: el DRC exigiría otros 0,5 mm de cobre a esa línea (1 mm en total al borde real).

## 3. Clases de red

| Clase | Redes | Pista | Separación | Vía |
|---|---|---|---|---|
| Default | Señales | 0,4 mm | 0,35 mm | 0,6 / 0,3 mm |
| Potencia | `+12V_IN`, `VIN`, `+5V`, `+5V_REG` | 0,8 mm | 0,35 mm | 0,8 / 0,4 mm |
| HV_220V | `/REL_*` (COM, NA, NC del relé) | 1,5 mm | 3 mm | 0,8 / 0,4 mm |

Los valores de JLCPCB de la sección 2 son límites de fabricación, no valores de diseño.
Por eso la clase Default usa 0,4 mm de pista y 0,35 mm de separación, casi el triple del
mínimo del fabricante. Las restricciones globales quedan en 0,2 mm solo como piso para las
excepciones justificadas de la sección 4.

El ancho de la clase es el valor con el que KiCad arranca cada pista nueva; no es un mínimo
del DRC. Se rutearon más finas (0,2–0,25 mm) solo las señales que pasan entre pines de los
zócalos del DevKit o entre pads de componentes SMD, donde 0,4 mm no entra. Todas llevan
menos de 50 mA (sección 5).

Pistas predefinidas: 0,2 / 0,25 / 0,4 / 0,5 / 0,8 / 1,5 mm.
Vías predefinidas: 0,6/0,3 mm (default), 0,8/0,3 mm y 0,8/0,4 mm.

## 4. Reglas personalizadas (`.kicad_dru`)

| Regla | Valor | Fundamento |
|---|---|---|
| HV_220V contra cualquier otra red | 3 mm (clase de red) | Separación mínima en aire que declara la bornera Phoenix MKDS 1,5/3-5,08 para su tensión nominal |
| Entre contactos del relé (COM, NA, NC) | 2,4 mm | Aislamiento funcional dentro del mismo circuito de 220 V; lo limita la propia bornera (pads de 2,6 mm con paso de 5,08 mm) |
| Alto mínimo de texto en serigrafía | 1,0 mm | Mínimo de JLCPCB para que el texto sea legible |
| Grosor mínimo de texto en serigrafía | 0,15 mm | Mínimo de JLCPCB (6 mil) |
| Entre CANH y CANL | 0,2 mm | Es un par diferencial: van juntos a 0,25 mm a propósito, para que el ruido les llegue igual a los dos |
| Pista contra pines de los zócalos J5–J8 | 0,3 mm | Paso de 2,54 mm con pads de 1,7 mm: el canal es de 0,84 mm y una pista de 0,2 mm centrada deja 0,32 mm por lado. Pasan CAN_TX y CAN_RX; no hay otro camino sin vías extra |

La separación real medida en la zona de 220 V es de 3,95 mm como mínimo.
Además, el área **Zona_220V** impide el relleno de cobre alrededor del relé y de J3,
y hay ranuras fresadas junto al pin COM.

El área **Antena_DevKit** prohíbe cobre, vías y componentes debajo de la antena del
ESP32-S3, y en esa zona hay un recorte de 14 × 25 mm sin FR-4.

## 5. Cálculo de ancho de pista (IPC-2221, capa externa)

I = 0,048 · ΔT^0,44 · A^0,725, con A = ancho × espesor en mil² (1 oz = 1,378 mil).

| Ancho | I máx. (ΔT = 10 °C) | I máx. (ΔT = 20 °C) | Uso en la placa | Corriente esperada |
|---|---|---|---|---|
| 0,2 mm | 0,74 A | 1,01 A | Señales | < 50 mA |
| 0,5 mm | 1,45 A | 1,96 A | 3,3 V | < 0,5 A |
| 0,8 mm | 2,03 A | 2,76 A | 12 V y 5 V | < 0,6 A |
| 1,5 mm | 3,21 A | 4,35 A | 220 V del relé | Carga limitada a 3 A |

El relé y la bornera admiten 10 A, pero las pistas de 1,5 mm limitan la carga
a unos **3 A** (ΔT = 10 °C). Para más corriente habría que ensancharlas o usar cobre de 2 oz.

No hay líneas de impedancia controlada: CAN trabaja a 1 Mbit/s o menos con pistas
cortas, y CANH/CANL se rutearon como par diferencial.

## 6. Verificación (ERC y DRC)

Verificación del 29/11/2026, repetida el 03/12/2026 con la clase Default en 0,4/0,35 mm.

El 03/12/2026, tras la devolución del profesor, se subió la clase Default a 0,4/0,35 mm.
El DRC marcó 39 errores de separación. Se corrigieron reacomodando el ruteo:

- Bus inferior (AN1, SW1, SW2, CAN_RX, CAN_TX): los tramos horizontales quedaron a 0,6 mm
  entre ejes, y DATA (GPIO2) pasó a la cara inferior en ese tramo.
- CAN_TX y CAN_RX: centrados en el canal entre pines de los zócalos.
- Zona del relé y de los LED: +5V, el cátodo de D7 y LED2 corridos; vía de GND de Q1 alejada.
- Fuente: VIN junto a TP4 en 0,6 mm; +5V_REG alejada de U1 y unida a D2 por el polígono;
  +3V3 junto a C1 en 0,5 mm; tres vías de GND corridas 0,2 mm.

DRC repetido el 03/12/2026 con las reglas nuevas: **0 errores, 0 pads sin conectar, 44 advertencias**.

| Verificación | Resultado |
|---|---|
| ERC del esquemático | 0 errores |
| Actualizar PCB desde esquemático (F8) | Sin cambios: esquemático y PCB sincronizados |
| DRC: errores | 0 |
| DRC: pads sin conectar | 0 |
| DRC: errores de huella | 0 |
| DRC: advertencias | 44, todas justificadas (ver abajo y el detalle en [Reporte_DRC.md](Reporte_DRC.md)) |

### Advertencias corregidas

En la primera corrida del DRC aparecieron 51 advertencias. Se corrigieron las que no
dependían de una decisión de diseño:

- Dos tramos de pista sueltos (CAN_TX y CAN_RX), restos del ruteo.
- Referencia de C1 cortada por el recorte de la antena.
- Referencias superpuestas (R11 sobre U1, C2 sobre R3, "Rev A" sobre el título) y
  rótulo de TP4 tapado por la máscara.
- Texto "EIE-FCEIA-UNR" en fuente TrueType con trazo menor a 0,15 mm: se pasó a la
  fuente de KiCad con trazo de 0,2 mm.

### Advertencias que quedan, y por qué

| Advertencia | Cantidad | Motivo |
|---|---|---|
| La huella no coincide con la copia de la biblioteca | 41 | Los modelos 3D se copiaron al repositorio y cada huella apunta a `${KIPRJMOD}/3d/...` en lugar de la biblioteca instalada. Por eso ya no es idéntica a la de la biblioteca. Actualizarlas desde la biblioteca devolvería las rutas a la instalación de KiCad y se perdería la portabilidad. |
| Serigrafía cortada por el borde (K1) | 1 | El contorno de serigrafía del relé cruza la ranura de aislación fresada junto al pin COM. El fabricante recorta esa serigrafía; no afecta la fabricación ni el armado. |
| Huella sin courtyard (logos G***) | 2 | Los dos logos son solo serigrafía y no tienen courtyard. La comprobación pasó de "ignorar" a "advertencia" para no perder el aviso en una huella real, así que los logos aparecen acá. No ocupan lugar en el armado. |

## Fuentes

- JLCPCB — PCB Capabilities: https://jlcpcb.com/capabilities/pcb-capabilities
- Phoenix Contact MKDS 1,5/2-5,08 (1715721) y MKDS 1,5/3-5,08 (1715734): https://www.phoenixcontact.com/us/products/1715721
- IPC-2221 (cálculo de ancho de pista) e IPC-2222B 10.1.1 (distancia al borde), según la planilla de revisión de la asignatura.
