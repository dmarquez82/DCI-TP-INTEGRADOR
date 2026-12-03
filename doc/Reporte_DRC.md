# Reporte de DRC — advertencias

Placa: `Placa_Carrier_ESP32-S3-DEVKIT.kicad_pcb` · KiCad 10 · DRC del 03/12/2026, 20:34  
Reglas: clase Default 0,4/0,35 mm, Potencia 0,8/0,35 mm, HV_220V 1,5/3 mm, más las reglas personalizadas del `.kicad_dru` (ver [Reglas_de_diseno.md](Reglas_de_diseno.md)).  
Reporte original de KiCad: [DRC_2026-12-03.rpt](DRC_2026-12-03.rpt)

## Resumen

| Resultado | Cantidad |
|---|---|
| Errores | 0 |
| Pads sin conectar | 0 |
| Errores de huella | 0 |
| Advertencias | 44 (todas justificadas) |

| Tipo de advertencia | Código KiCad | Cantidad |
|---|---|---|
| La huella no coincide con la copia de la biblioteca | `lib_footprint_mismatch` | 41 |
| Huella sin courtyard | `missing_courtyard` | 2 |
| Serigrafía cortada por el borde | `silk_edge_clearance` | 1 |

## 1. La huella no coincide con la copia de la biblioteca (41)

**Motivo:** los modelos 3D se copiaron a la carpeta `3d` del proyecto y cada huella apunta a `${KIPRJMOD}/3d/...` en lugar de la biblioteca instalada de KiCad. Por ese cambio de ruta la huella ya no es idéntica a la de la biblioteca. El cobre, los pads, la serigrafía y el courtyard no se modificaron.

**Por qué no se corrige:** actualizar las huellas desde la biblioteca volvería a poner las rutas de la instalación local de KiCad, y el modelo 3D dejaría de verse en otra computadora que abra el repositorio.

| Ref. | Huella (biblioteca:huella) | X (mm) | Y (mm) |
|---|---|---|---|
| C3 | `Capacitor_SMD:C_0805_2012Metric_Pad1.18x1.45mm_HandSolder` | 222.2 | 89 |
| C4 | `Capacitor_SMD:C_0805_2012Metric_Pad1.18x1.45mm_HandSolder` | 233.9 | 92.8 |
| C5 | `Capacitor_SMD:C_0805_2012Metric_Pad1.18x1.45mm_HandSolder` | 195.6 | 88.7 |
| C6 | `Capacitor_SMD:C_1206_3216Metric_Pad1.33x1.80mm_HandSolder` | 186.6 | 82.1 |
| C7 | `Capacitor_SMD:C_0805_2012Metric_Pad1.18x1.45mm_HandSolder` | 244 | 86.6 |
| D3 | `LED_SMD:LED_1206_3216Metric_Pad1.42x1.75mm_HandSolder` | 212.7 | 75.4 |
| D4 | `LED_SMD:LED_1206_3216Metric_Pad1.42x1.75mm_HandSolder` | 212.7 | 78.6 |
| D7 | `LED_SMD:LED_1206_3216Metric_Pad1.42x1.75mm_HandSolder` | 212.7 | 81.8 |
| FID1 | `Fiducial:Fiducial_1mm_Mask2mm` | 102.5 | 67 |
| FID2 | `Fiducial:Fiducial_1mm_Mask2mm` | 102.25 | 97.5 |
| FID3 | `Fiducial:Fiducial_1mm_Mask2mm` | 220 | 104.8 |
| J1 | `TerminalBlock_Phoenix:TerminalBlock_Phoenix_MKDS-1,5-2-5.08_1x02_P5.08mm_Horizontal` | 193 | 65.6 |
| J2 | `TerminalBlock_Phoenix:TerminalBlock_Phoenix_MKDS-1,5-3-5.08_1x03_P5.08mm_Horizontal` | 184.14 | 99.7 |
| J3 | `TerminalBlock_Phoenix:TerminalBlock_Phoenix_MKDS-1,5-3-5.08_1x03_P5.08mm_Horizontal` | 244.5 | 80.4 |
| J4 | `TerminalBlock_Phoenix:TerminalBlock_Phoenix_MKDS-1,5-3-5.08_1x03_P5.08mm_Horizontal` | 226.44 | 99.7 |
| J5 | `Connector_PinSocket_2.54mm:PinSocket_1x22_P2.54mm_Vertical` | 162.84 | 71.22 |
| J6 | `Connector_PinSocket_2.54mm:PinSocket_1x22_P2.54mm_Vertical` | 162.84 | 94.08 |
| J7 | `Connector_PinSocket_2.54mm:PinSocket_1x22_P2.54mm_Vertical` | 162.84 | 63.6 |
| J8 | `Connector_PinSocket_2.54mm:PinSocket_1x22_P2.54mm_Vertical` | 162.84 | 101.7 |
| JP1 | `Connector_PinHeader_2.54mm:PinHeader_1x02_P2.54mm_Vertical` | 238 | 88.025 |
| Q1 | `Package_TO_SOT_SMD:SOT-23` | 208 | 64 |
| R1 | `Resistor_SMD:R_1206_3216Metric_Pad1.30x1.75mm_HandSolder` | 234 | 89.2 |
| R2 | `Resistor_SMD:R_1206_3216Metric_Pad1.30x1.75mm_HandSolder` | 207.5 | 75.4 |
| R3 | `Resistor_SMD:R_1206_3216Metric_Pad1.30x1.75mm_HandSolder` | 207.5 | 78.6 |
| R4 | `Resistor_SMD:R_1206_3216Metric_Pad1.30x1.75mm_HandSolder` | 217 | 89.55 |
| R5 | `Resistor_SMD:R_1206_3216Metric_Pad1.30x1.75mm_HandSolder` | 217 | 100.7 |
| R6 | `Resistor_SMD:R_1206_3216Metric_Pad1.30x1.75mm_HandSolder` | 199.9 | 92.6 |
| R7 | `Resistor_SMD:R_1206_3216Metric_Pad1.30x1.75mm_HandSolder` | 186.5 | 88.5 |
| R8 | `Resistor_SMD:R_1206_3216Metric_Pad1.30x1.75mm_HandSolder` | 208 | 68 |
| R9 | `Resistor_SMD:R_1206_3216Metric_Pad1.30x1.75mm_HandSolder` | 208 | 71.2 |
| R10 | `Resistor_SMD:R_1206_3216Metric_Pad1.30x1.75mm_HandSolder` | 207.5 | 81.8 |
| R11 | `Resistor_SMD:R_1206_3216Metric_Pad1.30x1.75mm_HandSolder` | 195.5 | 83.2 |
| R12 | `Resistor_SMD:R_1206_3216Metric_Pad1.30x1.75mm_HandSolder` | 195.5 | 86.2 |
| R13 | `Resistor_SMD:R_1206_3216Metric_Pad1.30x1.75mm_HandSolder` | 248.6 | 86.6 |
| TP1 | `TestPoint:TestPoint_Keystone_5000-5004_Miniature` | 171 | 61.6 |
| TP2 | `TestPoint:TestPoint_Keystone_5000-5004_Miniature` | 176 | 61.6 |
| TP3 | `TestPoint:TestPoint_Keystone_5000-5004_Miniature` | 185.75 | 85 |
| TP4 | `TestPoint:TestPoint_Keystone_5000-5004_Miniature` | 191.25 | 84.25 |
| TP5 | `TestPoint:TestPoint_Keystone_5000-5004_Miniature` | 176 | 102 |
| TP6 | `TestPoint:TestPoint_Keystone_5000-5004_Miniature` | 171 | 102 |
| U3 | `Package_SO:SOIC-8_3.9x4.9mm_P1.27mm` | 228 | 89.5 |

## 2. Huella sin courtyard (2)

| Huella | X (mm) | Y (mm) |
|---|---|---|
| Logo `G***` | 158.8 | 82 |
| Logo `G***` | 130.161 | 80.7658 |

**Motivo:** son los dos logos, que solo tienen serigrafía y no son componentes que se monten. No necesitan courtyard.

**Por qué queda como advertencia:** la comprobación se pasó de *ignorar* a *advertencia* para que avise si alguna huella real queda sin courtyard. Los logos van a aparecer siempre en esta lista.

## 3. Serigrafía cortada por el borde (1)

| Objeto | X (mm) | Y (mm) |
|---|---|---|
| Rectangle on Edge.Cuts | 218 | 71.55 |
| Segment of K1 on F.Silkscreen | 221.65 | 69.05 |

**Motivo:** el contorno de serigrafía del relé K1 cruza la ranura de aislación fresada junto al pin COM (el rectángulo en Edge.Cuts). El fabricante recorta la serigrafía sobre el fresado.

**Por qué no se corrige:** el contorno es parte de la huella del relé y la ranura es necesaria para la aislación de 220 V. Que se pierda ese pedazo de línea no afecta la fabricación ni el armado.

## Comprobaciones desactivadas en el DRC

| Comprobación | Motivo |
|---|---|
| Extremo de pista no centrado en la vía | Desactivada por defecto en KiCad; no se modificó |
| Geometría de pistas de perfiles de sintonía | Desactivada por defecto en KiCad; la placa no tiene pistas con longitud ajustada |
| La huella no coincide con los filtros del símbolo | Desactivada por defecto en KiCad; no se modificó |
| El tipo de componente no coincide con los pads | Desactivada por defecto en KiCad; no se modificó |
