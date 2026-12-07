# Cómo encaré el challenge y qué dejé afuera

## Índice

1. [El criterio](#el-criterio)
2. [Cómo está organizado](#cómo-está-organizado)
3. [Qué dejé afuera, y por qué](#qué-dejé-afuera-y-por-qué)

## El criterio

Ninguna decisión es la correcta, y casi nunca hay una que sea todo ganancia: cada opción trae un costo. El criterio con el que tomé cada decisión de estos documentos es elegir la que deja el dolor más llevadero, el que Pampa puede sostener. Por eso cada una dice qué gana y qué resigna.

Pampa mueve plata con un core que hoy pierde plata: retiros pagados dos veces, una diferencia sin explicar en ARS y el 85% de los fondos crypto en una hot wallet con una sola clave. Con eso, encaré el challenge con cuatro reglas:

1. **Contener antes de diseñar.** Primero lo que hoy pone en riesgo los fondos o pierde plata: custodia, doble pago, confirmaciones por chain y conciliación. El diseño objetivo se construye después, al lado del sistema actual.
2. **Profundidad en lo crítico.** El Ledger, el ciclo de vida de depósitos y retiros y la custodia están bajados al detalle. El resto está a nivel de diseño: qué hace cada pieza, con quién habla y qué pasa si falla.
3. **Comprar lo que no diferencia, construir lo que define el negocio.** Se compra lo que es estándar en el mercado: la tecnología para firmar las transacciones crypto, el análisis de direcciones on-chain y los proveedores de fraude, AML y KYC. Se construye lo que registra y mueve la plata y lo que fija los precios: el registro contable, la ejecución de pagos, la conciliación y la cotización, porque ahí están el margen y el riesgo de Pampa.
4. **Cada decisión con su trade-off.** Qué elijo, qué resigno y por qué. Lo que falta del caso queda escrito como supuesto al final de cada documento.

## Cómo está organizado

Cada punto de la consigna tiene su documento. Todos arrancan con índice y resumen, y cierran con los supuestos.

**Parte 1 · Arquitectura del core de dinero**

- [1.1 · Arquitectura objetivo](1-core-de-dinero/1.1-arquitectura-objetivo.md)
- [1.1.A · Modelo de ledger](1-core-de-dinero/1.1.A-ledger.md)
- [1.1.B · Reintentos en integraciones](1-core-de-dinero/1.1.B-reintentos.md)
- [1.1.C · Ciclo de vida de depósitos y retiros](1-core-de-dinero/1.1.C-depositos-y-retiros.md)
- [1.1.D · Swaps fiat/crypto](1-core-de-dinero/1.1.D-swaps.md)
- [1.1.E · Conciliación automática](1-core-de-dinero/1.1.E-conciliacion.md)
- [1.2 · Plan de migración](1-core-de-dinero/1.2-migracion.md)
- [1.3 · Build vs buy](1-core-de-dinero/1.3-build-vs-buy.md)
- [1.4 · Diagramas](1-core-de-dinero/1.4-diagramas.md)

**Parte 2 · Seguridad y riesgo**

- [2.1 · Modelo de custodia de fondos crypto](2-seguridad-y-riesgo/2.1-custodia.md)
- [2.2 · Controles sobre movimientos de fondos](2-seguridad-y-riesgo/2.2-controles-de-fondos.md)
- [2.3 · Fraude y AML](2-seguridad-y-riesgo/2.3-fraude-y-aml.md)
- [2.4 · Incidente en la hot wallet de Ethereum](2-seguridad-y-riesgo/2.4-incidente-hot-wallet-eth.md)

**Parte 3 · Liderazgo y organización**

- [3.1 · Organización de ingeniería](3-liderazgo-y-organizacion/3.1-organizacion.md)
- [3.2 · Roadmap técnico de 12 meses](3-liderazgo-y-organizacion/3.2-roadmap-12-meses.md)
- [3.3 · Primeros 90 días](3-liderazgo-y-organizacion/3.3-primeros-90-dias.md)
- [3.4 · Métricas y reporte al board](3-liderazgo-y-organizacion/3.4-metricas-y-reporte-al-board.md)

## Qué dejé afuera, y por qué

Traté de cubrir lo general y lo más importante. Cada proceso, visto en detalle, tiene casos borde que un diseño real tiene que contemplar y que acá quedan fuera a propósito, para priorizar lo que no puede fallar:

- **Casos borde de cada proceso.** Por ejemplo, depósitos de tokens o redes no soportados, contracargos fiat y su disputa, órdenes al OTC que se ejecutan en partes o cambios de red en una chain. Están identificados donde aplican, pero no diseñados en detalle.
- **Valores numéricos.** Límites de exposición, umbrales de alto monto, tolerancias de conciliación y confirmaciones finales. Dejo definida la lógica; los valores se calibran con finanzas, riesgo y datos reales.
- **Detalle regulatorio y contractual por país.** El régimen cambiario argentino o si el PSP custodia los fondos o solo los procesa. Quedan como supuestos a validar.
- **Colombia y Chile.** El diseño está preparado para sumar países, con un adapter por proveedor y límites por moneda, pero no detallo cada uno.

**Con más tiempo, lo siguiente sería** bajar cada proceso a sus casos borde, validar los supuestos con los proveedores reales y calibrar los valores con datos de producción.
