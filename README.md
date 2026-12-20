# Guía Técnica Fiscal México 2026–2027: RESICO, IVA 7%, Retenciones CFDI 4.0 y Art. 69-B (SAT)

Referencia técnica abierta y práctica para contribuyentes, freelancers, arrendadores y contadores en México, mantenida por **[Solvo Studio](https://solvostudio.space/)** — creadores de **[SOLVO TAX](https://tax.solvostudio.space/)** (suite contable y fiscal 100% local-first y offline sin CIEC ni e.firma en la nube).

> **Aviso legal:** Esta guía es material informativo independiente, no afiliado al SAT. No sustituye el criterio profesional de un contador público certificado en auditorías activas.

---

## 1. Reforma RESICO 2027 (Clave SAT 626) y Regla Exacta del 56.25% en IVA 7%

Con la actualización publicada en el Diario Oficial de la Federación del 13 de noviembre de 2026 con vigencia 2027, el Régimen Simplificado de Confianza incorpora dos ajustes principales:

| Concepto RESICO (626) | Regla 2026 | Reforma 2027 |
|---|---|---|
| Tope anual Persona Física | $3,500,000 MXN | **$5,000,000 MXN** |
| Tope anual Persona Moral | $35,000,000 MXN | **$50,000,000 MXN** |
| Tasas ISR Art. 113-E LISR | 1.00% a 2.50% sobre cobros | 1.00% a 2.50% sobre cobros |
| Retención ISR a Persona Moral | 1.25% acreditable | 1.25% acreditable |
| Esquema de IVA | General 16% con acreditamiento | General 16% o Estímulo **7% sin acreditamiento** |

### Punto de equilibrio matemático del IVA 7% vs. 16%

- Esquema general: `IVA = 0.16 × (Ingresos − Gastos gravados)`
- Esquema estímulo 7%: `IVA = 0.07 × Ingresos`
- Igualando ambas expresiones:

```text
0.16 × (1 - g) = 0.07
g = (0.16 - 0.07) / 0.16 = 0.5625  (56.25%)
```

- Si tus gastos deducibles con IVA son **menores al 56.25%** de tus ingresos cobrados, el estímulo al **7%** reduce tu pago mensual de IVA.
- Si tus gastos superan el **56.25%**, te conviene mantener el **16%** con acreditamiento.

**Herramienta gratuita sin registro (100% local en navegador):**  
👉 [Calculadora RESICO 2027, IVA 7% vs 16% y comparativa contra PFAE 612](https://tax.solvostudio.space/calculadora-resico-2027/)

---

## 2. Tabla Oficial de Retenciones CFDI 4.0 y Cálculo Inverso

Cuando una Persona Física cotiza un monto **neto libre** a una Persona Moral, debe calcular el subtotal inverso:

```text
Subtotal = Monto Neto ÷ (1 + Tasa IVA - Retención ISR - Retención IVA)
```

| Escenario CFDI 4.0 | IVA | Ret. ISR | Ret. IVA | Factor Neto |
|---|---:|---:|---:|---:|
| RESICO PF → PM (servicios profesionales) | 16.00% | 1.25% | 10.6667% | `1.040833` |
| RESICO PF → PM (solo retención ISR) | 16.00% | 1.25% | 0.00% | `1.147500` |
| Honorarios 612 → PM | 16.00% | 10.00% | 10.6667% | `0.953333` |
| Arrendamiento 606 → PM | 16.00% | 10.00% | 10.6667% | `0.953333` |
| Fletes / autotransporte terrestre → PM | 16.00% | 0.00% | 4.00% | `1.120000` |
| Servicios médicos exentos → PM | Exento | 10.00% | 0.00% | `0.900000` |
| Región Fronteriza (estímulo 8%) | 8.00% | 0.00% | 0.00% | `1.080000` |

**Ejemplo práctico (Honorarios 612 → PM para recibir $25,000.00 MXN netos por SPEI):**
- Subtotal: `$26,223.78`
- (+) IVA 16%: `$4,195.80`
- (−) Retención ISR 10%: `$2,622.38`
- (−) Retención IVA 10.6667%: `$2,797.20`
- (=) Neto exacto en banco: **`$25,000.00 MXN`**

**Herramienta gratuita sin registro:**  
👉 [Cotizador Inverso de Retenciones CFDI 4.0](https://tax.solvostudio.space/cotizador-retenciones-cfdi/)

---

## 3. Auditoría Preventiva Lista 69-B del SAT (EFOS / EDOS)

Antes de liberar pagos SPEI o generar el archivo batch DIOT, verifica el estatus de tus proveedores bajo el Artículo 69-B del CFF:

| Estatus SAT 69-B | Fundamento | Acción recomendada para el receptor (EDOS) |
|---|---|---|
| **Presunto** | Art. 69-B párrafo 2° CFF | Frenar nuevos pagos, reunir expediente de materialidad y monitorear DOF. |
| **Definitivo** | Art. 69-B párrafo 5° CFF | Excluir de deducción/IVA y DIOT, o acreditar materialidad dentro de **30 días hábiles**. |
| **Desvirtuado** | Resolución favorable SAT | Archivar oficio de desvirtuación junto con XML y comprobantes bancarios. |
| **Sentencia Favorable** | Resolución judicial firme | Documentar oficio y fecha de publicación en el expediente anual. |

**Herramienta gratuita offline (12,146 RFCs locales, 0 KB en nube):**  
👉 [Validador Masivo de Lista 69-B (EFOS) del SAT](https://tax.solvostudio.space/validador-69b/)

---

## 4. Arrendamiento Régimen 606 (Deducción Ciega 35% vs. Gastos Reales)

Conforme al Artículo 115 de la LISR, los arrendadores pueden elegir entre deducir el **35% de rentas cobradas sin comprobantes + impuesto predial** o deducir gastos reales comprobados con CFDI (además de incluir el nodo obligatorio `<cfdi:CuentaPredial>` conforme al Art. 29-A CFF).

**Herramienta gratuita:**  
👉 [Calculadora Arrendamiento Régimen 606](https://tax.solvostudio.space/arrendamiento-606/)

---

## 5. Suite Completa y Ecosistema Solvo Studio (México)

- **Suite Contable y Fiscal Local-First (0 KB en nube, sin CIEC):** [SOLVO TAX (`tax.solvostudio.space`)](https://tax.solvostudio.space/) · [Precios estructurados (`pricing.md`)](https://tax.solvostudio.space/pricing.md)
- **Software Propio Local-First en Pago Único (2 exhibiciones, 0% comisión):** [Solvo Studio (`solvostudio.space`)](https://solvostudio.space/)
  - [Catálogo / Menú Web + Pedidos a WhatsApp ($2,990 MXN promo)](https://solvostudio.space/whatsapp/)
  - [Sistema POS Local-First Offline (tickets 80mm + Corte X/Z)](https://solvostudio.space/pos/)
  - [Menú QR + Pedidos Propios (0% comisión + Cocina KDS)](https://solvostudio.space/pedidos/)
  - [Tienda en Línea Boutique sin rentas de Shopify](https://solvostudio.space/tienda/)
