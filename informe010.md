**INFORME DE FACTIBILIDAD TÉCNICA-TEÓRICA**  
**PROYECTO: REACTOR HÍBRIDO FUSIÓN-FISIÓN DE CONFINAMIENTO AVANZADO (RHFF-CA)**  
*Clasificación: Confidencial – Uso industrial estratégico*

---

### 1. Resumen Ejecutivo
Se evalúa la viabilidad teórica y técnica de un reactor nuclear híbrido compuesto por un núcleo de plasma de fusión (deuterio-tritio), una capa fértil de uranio-238/torio-232 para multiplicación de energía por fisión, y una envoltura externa de confinamiento basada en **superconductores de alta temperatura** (confinamiento magnético activo) o **superaislantes** (confinamiento pasivo/gravitatorio). El concepto hereda principios de la astrofísica subestelar, adaptándolos a ingeniería terrestre.

**Conclusiones preliminares:**
- **Confinamiento magnético (superconductor):** Factible a mediano plazo (escala tipo ARC/SPARC). Tamaño: radio mayor 3-6 m. Compatible con capa fértil de uranio.
- **Confinamiento pasivo (superaislante):** Inviable como reactor terrestre; requiere masas planetarias (>13 M<sub>J</sub>) para ignición gravitatoria. Solo útil como concepto de acumulación térmica en sistemas inerciales comprimidos externamente.

---

### 2. Introducción y Objetivos
El objetivo es diseñar un sistema de capas que integre fusión nuclear controlada y fisión inducida por neutrones, envuelto en materiales que minimicen las pérdidas energéticas o actúen como confinamiento activo. Se analizan dos configuraciones: **A) Envoltura superconductora (confinamiento magnético)** y **B) Envoltura superaislante (confinamiento inercial/gravitatorio)**. Se considera la inyección de uranio como capa fértil y la posibilidad de operar con mezclas de hidrógeno (D-T) e isótopos fisionables.

---

### 3. Descripción del Sistema de Capas Propuesto
#### 3.1 Configuración A: Envoltura Superconductora (Tokamak Híbrido)
| Capa | Material/Función | Parámetros Operativos |
|------|------------------|------------------------|
| 1. Plasma central | D-T, iones a 10-20 keV (~10⁸ K) | Densidad n ~ 10²⁰ m⁻³, presión ~2-5 atm |
| 2. Primera pared | Tungsteno o grafito | Temperatura superficial < 2000 K |
| 3. Manto fértil | U-238 o Th-232 en matriz de litio | Espesor 0.5-1 m, multiplicación energética Qm ≈ 5-10 |
| 4. Blindaje neutrónico | Carburo de boro, agua | Reduce flujo a < 10¹⁴ n/cm²/s en imanes |
| 5. Imán superconductor | REBCO (YBaCuO), 20-30 K | Campo toroidal 12-20 T, radio mayor ~3.3 m |
| 6. Criostato | Vacío + superaislamiento multicapa | Temperatura externa ~300 K |

**Masa total estimada:** 500-2000 toneladas.  
**Dimensiones:** 8-15 m de diámetro total.  
**Potencia térmica objetivo:** 500 MW – 2 GW.

#### 3.2 Configuración B: Envoltura Superaislante (Concepto Astrofísico Adaptado)
| Capa | Material/Función | Condiciones Extremas |
|------|------------------|-----------------------|
| 1. Núcleo de plasma D-T | Autocomprimido gravitatoriamente | T<sub>c</sub> > 10⁶ K (solo fusión deuterio) o >3×10⁶ K (H) |
| 2. Manto de uranio | U-238 + hidrógeno | Masa total > 13 M<sub>J</sub> (~2.5×10²⁸ kg) |
| 3. Aislante externo | Aerogel de carbono hipotético + capas reflectantes | Reduce L superficial, pero no altera equilibrio virial |

**Masa requerida:** ≥ 13 masas de Júpiter → **Inviable para ingeniería terrestre.**  
**Tamaño:** Radio ~0.9-1.4 R<sub>J</sub> (~70.000 km).

---

### 4. Análisis de Factibilidad Técnica
#### 4.1 Física del Plasma y Criterio de Ignición
- **Caso A (magnético):** Se requiere cumplir el criterio de Lawson para D-T:  
  $$n \cdot \tau_E \cdot T > 3 \times 10^{21}\ \text{keV·s/m}^3$$  
  Con imanes REBCO de 20 T, los diseños compactos (SPARC) predicen Q>2. Incorporar manto fértil permite Q efectiva >10.
- **Caso B (gravitatorio/pasivo):** La única fuerza confinante es la gravedad. El teorema del virial para gas degenerado-electrónico exige masa mínima:  
  $$T_c \approx \frac{2}{5} \frac{G M \mu m_H}{k R} \quad\Rightarrow\quad M \geq 0.08\ M_\odot\ (\text{hidrógeno}),\ M \geq 0.013\ M_\odot\ (\text{deuterio})$$  
  Ningún material superaislante altera esta masa crítica. El confinamiento pasivo solo sirve si se comprime externamente (inercial).

#### 4.2 Materiales y Superconductores
- **REBCO comercial** alcanza densidades de corriente >500 A/mm² a 20 K, 20 T. Factible para construcción modular.
- La capa fértil de U-238 soporta temperaturas de ~1000 K con refrigeración por litio líquido; la reacción de fisión inducida por neutrones de 14 MeV es bien conocida (sección eficaz σ<sub>f</sub> ≈ 1 barn).
- **El superaislante perfecto no existe** para T > 2000 K; los aerogeles se degradan, y la radiación térmica domina las pérdidas (ley de Stefan-Boltzmann).

#### 4.3 Gestión de la Entropía
- En el tokamak (A), la entropía del plasma se controla inyectando potencia externa (calentamiento) y extrayendo cenizas de helio. El subsistema del manto de uranio opera a mucha menor entropía, generando trabajo útil.
- En el caso B, la entropía específica del núcleo debe ser suficientemente alta para evitar la degeneración prematura; esto solo se logra con masas astronómicas y tiempos de enfriamiento de millones de años.

---

### 5. Factibilidad Teórica: Modelos y Ecuaciones Gobernantes
Se utiliza el sistema de ecuaciones de estructura estelar adaptado a capas artificiales:

1. **Equilibrio hidrostático:**  
   $$\frac{dP}{dr} = -\frac{G m(r) \rho(r)}{r^2}$$
   Para el caso A, se sustituye por equilibrio magnetohidrodinámico (∇P = J × B).

2. **Ecuación de estado:**  
   Gas ideal + presión de radiación + presión degenerada (en caso B).

3. **Generación de energía:**  
   - Fusión: $\epsilon_{DT} \propto \rho X_D X_T T^{\alpha}$ ($\alpha \sim 4$).  
   - Fisión en manto: $\epsilon_{fis} \propto \phi \cdot n_{U238} \cdot \sigma_f$, donde $\phi$ es el flujo neutrónico de fusión.

4. **Transporte de energía:**  
   Radiativo o convectivo según el gradiente de temperatura. En la capa superaislante se modela como conducción con $k \to 0$ (idealización).

**Resultado clave:** La configuración A es teóricamente sólida. La configuración B solo es válida si $M > 10^{28}$ kg, lo que la descarta como dispositivo industrial.

---

### 6. Comparación de Factibilidad
| Parámetro | Superconductor (A) | Superaislante (B) |
|-----------|-------------------|-------------------|
| Masa necesaria | < 2000 ton | > 2.5×10²⁸ kg |
| Tamaño | ~10 m | ~70.000 km |
| Densidad de potencia | ~5 MW/m³ (plasma) | ~10⁻³ W/m³ (enana marrón) |
| Tecnología crítica | Imanes REBCO, criogenia | No existe material superaislante a >10⁶ K |
| Plazo estimado | Década 2030-2040 | No viable (fuera de la astrofísica) |

---

### 7. Evaluación de Riesgos y Cuellos de Botella Técnicos
- **Superconductor:** Estabilidad mecánica bajo ciclos térmicos, protección contra quench, daño neutrónico a largo plazo.
- **Manto de uranio:** Refrigeración segura, extracción de plutonio generado, no proliferación.
- **Superaislante:** No existe material que mantenga integridad estructural a temperaturas de fusión sin refrigeración activa.
- **Entropía y degeneración:** En sistemas artificiales, la baja masa implica que el subsistema plasma nunca alcanza $T_c$ sin confinamiento externo activo.

---

### 8. Conclusiones y Recomendaciones
1. **El reactor híbrido con envoltura superconductora (Configuración A) es teóricamente factible** y representa una vía prometedora para energía de fusión comercial con multiplicación por fisión. Se recomienda incrementar I+D en imanes de alta temperatura y ciclos de combustible U-233/Th-232.
2. **La envoltura superaislante (Configuración B) es físicamente inviable** para un reactor terrestre; solo tiene aplicación como modelo teórico de objetos subestelares. No se recomienda inversión industrial en esta línea.
3. Se sugiere construir un demostrador a escala reducida (R~1.5 m, B~15 T) con manto fértil simulado para validar el acoplamiento fusión-fisión hacia 2035.
4. Cualquier desarrollo que involucre materiales fisionables debe incorporar salvaguardias del OIEA desde la fase de diseño.

---

**Firma:**  
*Departamento de Ingeniería Conceptual Avanzada*  
*Fecha: 23 de abril de 2026*
