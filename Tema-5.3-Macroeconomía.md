# 📙 Guía de estudio — Macroeconomía

### IF-6200 · Economía de la Computación — Tema 5.3 (Semanas 4 y 5)

> **Basada en:** *Tema 5.3 Macroeconomía* — Medición de la producción · Modelo de dos sectores · Política fiscal y monetaria · Problemas macroeconómicos. Datos de Costa Rica al cierre de 2025.

---

## 🧭 Cómo usar esta guía

| Técnica | Dónde está | Cómo aprovecharla |
|---|---|---|
| **Organizador previo** | El mapa de la ruta | Léelo primero: todo el tema es una sola historia |
| **Ejemplos resueltos** | Cajas 🧮 | Tapa la solución y resuelve tú primero |
| **Anclaje en datos reales** | Cajas 🇨🇷 | Asocia cada concepto con una cifra de Costa Rica |
| **Práctica de recuperación** | Cajas ✅ y el quiz de 60 preguntas | Responde sin mirar; fallar y corregir enseña más que releer |
| **Interrogación elaborativa** | Cajas ⚠️ y 💡 | Pregúntate *por qué* funciona así |

**Plan de 4 sesiones:**

```
Sesión 1 → Partes I y II   (macro y PIB)                    + preguntas 1–14
Sesión 2 → Parte III       (modelo de dos sectores)          + preguntas 15–31
Sesión 3 → Partes IV y V   (política fiscal, dinero, BCCR)   + preguntas 32–47
Sesión 4 → Parte VI        (desempleo, inflación, ciclos)    + preguntas 48–60
Repaso (20 min, 3 días después) → "Fórmulas en una hoja" + preguntas falladas
```

---

## 🗺️ La ruta en una imagen

```
            MEDIR                  ENTENDER                  ACTUAR                 DIAGNOSTICAR
     ┌──────────────┐      ┌──────────────────┐      ┌──────────────────┐      ┌──────────────────┐
     │     PIB      │      │ MODELO 2 SECTORES│      │ POLÍTICA FISCAL  │      │   PROBLEMAS      │
     │ 3 enfoques   │ ───► │ C = C₀ + c·Yd    │ ───► │ gasto e impuestos│ ───► │ desempleo        │
     │ nominal/real │      │ S = I            │      │ (Gobierno)       │      │ inflación        │
     │ deflactor    │      │ k = 1/(1−PMgC)   │      │ POLÍTICA MONET.  │      │ ciclos           │
     │ limitaciones │      │                  │      │ dinero, TPM(BCCR)│      │ comercio exterior│
     └──────────────┘      └──────────────────┘      └──────────────────┘      └──────────────────┘
      "¿cuánto hay?"        "¿cómo se mueve?"          "¿cómo se corrige?"       "¿qué anda mal?"
```

---

# PARTE I · ¿Qué estudia la macroeconomía?

> **Macroeconomía:** estudia la **economía como un todo**: los **grandes agregados** —producción, empleo, precios y comercio— en lugar de los mercados individuales.

| | **Microeconomía** | **Macroeconomía** |
|---|---|---|
| **Unidad de análisis** | Consumidores y empresas | El país y sus agregados |
| **Pregunta típica** | ¿Cuánto producir de un bien? | ¿Por qué crece o se contrae la economía? |
| **Variables** | Precios y cantidades por mercado | PIB, empleo, inflación, comercio |
| **Ejemplo** | El precio de un servicio de software | El crecimiento del PIB de Costa Rica |

> 💡 **Piénsalo así:** la micro mira **los árboles**; la macro mira **el bosque**.

---

# PARTE II · Medición de la producción nacional

## 2.1 El Producto Interno Bruto (PIB)

> **PIB:** valor de mercado de todos los bienes y servicios **finales** producidos **dentro de un país** durante un período determinado, generalmente un año.

Cada palabra de la definición cuenta:

| Palabra clave | Qué significa | Por qué importa |
|---|---|---|
| **Finales** | No se cuentan los bienes intermedios | Para **evitar la doble contabilización** |
| **Dentro del país** | Se mide la producción en el territorio | **No importa la nacionalidad del dueño** |
| **Valor de mercado** | Se expresa en dinero | Permite **sumar bienes muy distintos** |

> ⚠️ **Error frecuente:** pensar que el PIB mide lo que producen *los costarricenses*. Mide lo que se produce *en Costa Rica*: una empresa estadounidense en una zona franca de Heredia **sí** suma al PIB costarricense.

> 💡 **Doble contabilización, con un ejemplo:** si un productor vende café en grano a ₡1 000 y la cafetería lo vende preparado a ₡3 000, el PIB suma **₡3 000**, no ₡4 000. Los ₡1 000 del grano ya están dentro del precio final.

> 🇨🇷 **Dato:** el PIB nominal de Costa Rica ronda **₡52 billones** al cierre de 2025. Es el "tamaño" de la economía con el que se comparan la deuda, el gasto y el comercio.

## 2.2 Tres formas de calcular el mismo PIB

> **Los tres enfoques deben dar el mismo resultado:** todo lo que se produce **se gasta** y se convierte en **ingreso** para alguien.

| Enfoque | Qué suma | Fórmula |
|---|---|---|
| **Del gasto** (el más usado) | Todo lo que gastan los agentes económicos | **PIB = C + I + G + (X − M)** |
| **Del ingreso** | Las rentas de los factores | **PIB = W + R + i + B** |
| **Del valor agregado** | El valor añadido en cada etapa de la producción | **PIB = Σ valor agregado** |

**Leyenda:** C = consumo · I = inversión · G = gasto público · X = exportaciones · M = importaciones · W = salarios · R = rentas · i = intereses · B = beneficios (ganancias).

> 🔑 **Mnemotecnia:** **G**asto = **G**astan · **I**ngreso = **I**ngresan · **V**alor agregado = **V**an agregando en cada etapa.

## 2.3 PIB nominal vs. PIB real

| | **PIB NOMINAL** | **PIB REAL** |
|---|---|---|
| **Se valora a…** | **Precios corrientes** (del año en curso) | **Precios constantes** de un año base |
| **Qué mide** | Mezcla cambios de **cantidad y de precios** | Aísla los precios: mide el **verdadero crecimiento** de la producción |
| **Riesgo** | Puede "inflarse" solo por la inflación | — |

### El deflactor del PIB

```
Deflactor = (PIB nominal / PIB real) × 100
```

Mide el **nivel general de precios de todo lo producido** y relaciona ambos PIB.

> 🧮 **Ejemplo resuelto:** PIB nominal = ₡1 100; PIB real = ₡1 000.
> Deflactor = (1 100 ÷ 1 000) × 100 = **110** → los precios están un 10 % por encima del año base.

> 🧮 **Caso clave:** si el PIB nominal sube 8 % pero los precios subieron 8 %, **el PIB real no creció**. En 2022 Costa Rica tuvo inflación de **8,28 %**: por eso separar precio de cantidad es esencial.

## 2.4 El crecimiento reciente de Costa Rica 🇨🇷

| Indicador | Valor |
|---|---|
| Crecimiento del PIB real 2023 | **5,1 %** |
| Crecimiento estimado del PIB 2025 | **≈ 3,6 %** |
| Peso de las exportaciones en el PIB | **34 %** |

- **Qué lo impulsa:** la **demanda interna** (consumo e inversión) y el dinamismo de las **zonas francas** y los **servicios de alto valor agregado**.
- **Por qué se desaceleró en 2025:** **menor consumo de los hogares** y **caída de algunas exportaciones de servicios y del turismo**.

## 2.5 Limitaciones del PIB

| Limitación | Qué deja fuera |
|---|---|
| **No mide la distribución** | Un PIB alto puede convivir con gran desigualdad |
| **Ignora el ambiente** | No descuenta el agotamiento de recursos ni la contaminación |
| **Excluye la economía informal** | La producción no registrada y el trabajo del hogar |
| **No mide bienestar** | Salud, educación o tiempo libre no se reflejan directamente |

> 🇨🇷 **Por qué importa aquí:** el empleo informal en Costa Rica ronda el **37,8 %**. Una porción importante de la actividad queda fuera del PIB.

> ✅ **Compruébalo:** si una persona cocina en casa en lugar de ir a un restaurante, ¿sube o baja el PIB? *(Baja: el trabajo del hogar no se registra, la comida del restaurante sí.)*

---

# PARTE III · El modelo de una economía de dos sectores

## 3.1 El flujo circular: hogares y empresas

Es un **modelo simplificado**: solo **hogares y empresas**, **sin gobierno ni sector externo**, para aislar la relación consumo–ahorro–inversión.

```
                  gasto en consumo (C)
        ┌──────────────────────────────────────┐
        │                                      ▼
   ┌─────────┐                           ┌──────────┐
   │ HOGARES │                           │ EMPRESAS │
   │ aportan │                           │ producen │
   │ factores│                           │ bienes y │
   │ consumen│                           │ servicios│
   └─────────┘                           └──────────┘
        ▲                                      │
        └──────────────────────────────────────┘
          ingresos (salarios, rentas, ganancias)

   FILTRACIÓN: el ahorro (S) sale del flujo
   INYECCIÓN:  vuelve como inversión (I) cuando las empresas lo usan para producir más
   EQUILIBRIO: S = I
```

## 3.2 El consumo y sus determinantes

> **Consumo (C):** gasto de los hogares en bienes y servicios. Es el **componente más grande** de la demanda agregada.

| Determinante | Efecto |
|---|---|
| **Ingreso disponible** | **El factor principal**: a mayor ingreso después de impuestos, mayor consumo |
| **Riqueza acumulada** | Los hogares con más patrimonio tienden a gastar más |
| **Tasa de interés** | Tasas altas **encarecen el crédito** y frenan el consumo a plazos |
| **Expectativas** | La confianza sobre el futuro anima o retrae el gasto presente |

## 3.3 La función consumo

```
C = C₀ + c · Yd
```

| Símbolo | Nombre | Significado |
|---|---|---|
| **C₀** | Consumo autónomo | Lo que se gasta **aun sin ingreso** (mínimo de subsistencia) |
| **c** | Propensión marginal a consumir (PMgC) | De cada colón adicional, **cuánto se consume** |
| **Yd** | Ingreso disponible | Ingreso de los hogares **después de impuestos** |

```
PMgC = ΔC / ΔYd        con   0 < c < 1
```

> 🧮 **Ejemplo resuelto:** un hogar recibe **₡100 000** adicionales y gasta **₡80 000**.
> PMgC = 80 000 ÷ 100 000 = **0,80** → consume el 80 % de cada colón extra y **ahorra el 20 %**.

> 💡 **Conexión con Métodos Numéricos:** la PMgC es la **pendiente** de la función consumo, una tasa de cambio (derivada discreta).

## 3.4 El ahorro

Como el ingreso **solo puede consumirse o ahorrarse**, la función ahorro es la contraparte exacta de la función consumo:

```
S = −C₀ + (1 − c) · Yd

PMgC + PMgS = 1
```

> 🧮 Si c = 0,80 → **PMgS = 0,20**.

> ⭐ **¿Por qué importa el ahorro?** Es **la fuente de la inversión**: lo que los hogares no gastan financia, a través del sistema financiero, maquinaria, tecnología e infraestructura. **Sin ahorro no hay inversión sostenible, y sin inversión no hay crecimiento de largo plazo.**

> ⚠️ **Error frecuente:** creer que el −C₀ de la función ahorro es un error de signo. No: con ingreso cero, el hogar consume C₀ igual, así que **desahorra** (se endeuda o gasta ahorros previos).

## 3.5 La inversión y sus determinantes

> **Inversión (I):** gasto de las **empresas** en **bienes de capital**: maquinaria, equipo, construcción y tecnología. Es el **componente más volátil** de la demanda, porque depende de expectativas.

| Determinante | Efecto |
|---|---|
| **Tasa de interés** | Es el **costo del financiamiento**: tasas bajas hacen rentables más proyectos |
| **Expectativas de ganancia** | Se invierte si se espera vender y obtener beneficio futuro |
| **Nivel de demanda** | Una economía en expansión anima a ampliar la capacidad productiva |
| **Clima de negocios** | Estabilidad, impuestos y reglas claras atraen la inversión, incluida la extranjera |

> 🇨🇷 Costa Rica captó cerca del **52 % de las nuevas inversiones en dispositivos médicos** de América Latina: señal de un **clima de negocios** atractivo.

> ⚠️ **Error frecuente:** en economía, comprar acciones o poner dinero a plazo **no es inversión**: es ahorro. Inversión es comprar **bienes de capital** que aumentan la capacidad de producir.

| | **Consumo** | **Inversión** |
|---|---|---|
| Quién gasta | Hogares | Empresas |
| En qué | Bienes y servicios | Bienes de capital |
| Rasgo | El componente **más grande** | El componente **más volátil** |

## 3.6 Equilibrio y efecto multiplicador

### Condición de equilibrio

```
Y = C + I          (la producción es igual al gasto planeado)
      ⇕
S = I              (forma equivalente: el ahorro iguala a la inversión)
```

**Ajuste:** si el gasto planeado **supera** la producción, las empresas **amplían la producción** hasta restablecer el equilibrio.

### El multiplicador

Un aumento del gasto autónomo eleva el ingreso **en una proporción mayor**, porque se reactiva **en cadena**.

```
k = 1 / (1 − PMgC) = 1 / PMgS
```

> 🧮 **Ejemplo del curso:** PMgC = 0,80 → k = 1 ÷ 0,20 = **5**. Una inversión nueva de **₡1 000** puede elevar el ingreso hasta en **₡5 000**.

**¿Por qué 5? Sigue la cadena:**

```
Ronda 1:  una empresa invierte ₡1 000 → alguien recibe ₡1 000 de ingreso
Ronda 2:  gasta el 80 %              → otro recibe ₡800
Ronda 3:  gasta el 80 % de 800       → otro recibe ₡640
Ronda 4:                              → ₡512
   …                                   …
TOTAL:  1 000 + 800 + 640 + 512 + … = ₡5 000
```

Es una **serie geométrica** de razón 0,80: suma = 1 000 ÷ (1 − 0,80) = 5 000.

> 🔑 **Regla:** a **mayor PMgC**, **mayor multiplicador** (el dinero "rebota" más veces antes de filtrarse al ahorro).

| PMgC | PMgS | Multiplicador k |
|---|---|---|
| 0,50 | 0,50 | 2 |
| 0,75 | 0,25 | 4 |
| 0,80 | 0,20 | 5 |
| 0,90 | 0,10 | 10 |

> ✅ **Compruébalo:** con PMgC = 0,90, ¿cuánto sube el ingreso si la inversión aumenta ₡500? *(k = 10 → ₡5 000.)*

---

# PARTE IV · El gobierno y la política fiscal

## 4.1 El sector público en Costa Rica

El Estado participa en la economía como **productor, regulador y redistribuidor**.

> **Política fiscal:** el uso del **gasto y los impuestos** para influir en la actividad económica.

| Componente | Qué incluye |
|---|---|
| **Gobierno Central** | Ministerios y poderes del Estado; recauda impuestos y ejecuta el presupuesto nacional |
| **Instituciones autónomas** | CCSS, ICE, bancos estatales y universidades, con autonomía de gestión |
| **Gobiernos locales** | Municipalidades que administran servicios y tributos cantonales |

> 🇨🇷 **Rasgo distintivo:** Costa Rica **no tiene ejército desde 1948**; el gasto se reorienta a salud, educación y seguridad social.

## 4.2 Ingresos y gastos del gobierno

| **INGRESOS** | Ejemplos | **GASTOS** | Ejemplos |
|---|---|---|---|
| **Tributarios** | Impuesto sobre la renta, **IVA (13 %)**, aranceles | **Corrientes** | Salarios, pensiones, transferencias sociales |
| **No tributarios** | Tasas, multas, utilidades de empresas públicas | **De capital** | Inversión pública: carreteras, hospitales, escuelas |
| **Financiamiento** | Deuda interna y externa cuando el ingreso no alcanza | **Intereses** | Servicio de la deuda: **4,4 % del PIB en 2025** |

> 🔑 **Déficit fiscal** = gasto total **>** ingreso total.

## 4.3 Objetivos e instrumentos de la política económica

**Los 4 objetivos:** crecimiento sostenido · pleno empleo · estabilidad de precios · equilibrio externo.

| Tipo de política | Instrumento | Consecuencia |
|---|---|---|
| **Expansiva** | **Más gasto** o **menos impuestos** | Estimula la demanda, pero **puede aumentar el déficit** |
| **Contractiva** | **Menos gasto** o **más impuestos** | **Enfría la economía** y ordena las finanzas |

> ⭐ **Disyuntiva central:** estabilizar la economía **sin comprometer la sostenibilidad de la deuda**.

## 4.4 Regla fiscal y deuda pública 🇨🇷 (2025)

| Indicador | Valor |
|---|---|
| Deuda / PIB al cierre de 2025 | **60,4 %** (58,9 % en 2024; 61,1 % en 2023) |
| Déficit financiero | **3,4 %** (mejora frente a 3,7 % en 2024) |
| Calificación de Fitch | **+3 escalones** de mejora |

> **¿Qué implica cruzar el 60 %?** La **Ley 9635** (Fortalecimiento de las Finanzas Públicas) activa el **tramo más estricto de la regla fiscal**: un **tope severo al crecimiento del gasto corriente** para asegurar la sostenibilidad.

---

# PARTE V · El dinero y la financiación de la economía

## 5.1 El dinero y sus funciones

> **Dinero:** cualquier activo **aceptado de forma general como medio de pago**.

| Función | Qué hace | Ejemplo |
|---|---|---|
| **Medio de cambio** | Se acepta para comprar bienes y servicios; **evita el trueque** | Pagar la soda con colones |
| **Unidad de cuenta** | Expresa y **compara el precio de todo** en una misma medida | Saber que una laptop "vale" 400 almuerzos |
| **Depósito de valor** | Permite **guardar poder de compra** para el futuro | Ahorrar para comprar algo el próximo año |

> ⭐ **La inflación erosiona sobre todo la función de depósito de valor:** el dinero pierde poder de compra con el tiempo.

## 5.2 El sistema bancario y el Banco Central

| **Bancos comerciales** | **Banco Central de Costa Rica (BCCR)** |
|---|---|
| **Intermediarios financieros:** captan depósitos del público y otorgan crédito | **Autoridad monetaria** del país (autónoma) |
| **Crean dinero bancario** mediante el sistema de **reservas fraccionarias**: por cada colón depositado prestan una parte y guardan el resto | 1. Mantener la **estabilidad de precios** (meta de inflación **3 % ± 1**) |
| En Costa Rica coexisten bancos **estatales** (Banco Nacional, Banco de Costa Rica) y **privados** | 2. **Emitir la moneda** y regular la oferta monetaria |
| | 3. Administrar las **reservas internacionales** |
| | 4. Velar por un **sistema de pagos eficiente** |

> 🔑 **La diferencia clave:** los bancos comerciales **crean crédito**; el BCCR **fija las reglas monetarias**.

## 5.3 Oferta y demanda de dinero

| **Oferta monetaria** | **Demanda de dinero** |
|---|---|
| Cantidad total de dinero en circulación; **la controla el Banco Central** | **Deseo de mantener dinero líquido** |
| **M1** = efectivo + depósitos a la vista | Motivo **transacción**: para comprar |
| **M2** = M1 + depósitos de ahorro a plazo | Motivo **precaución**: para imprevistos |
| | Motivo **especulación**: según la tasa de interés |

> ⭐ **El precio del dinero es la tasa de interés.** El equilibrio entre oferta y demanda de dinero determina la tasa de interés, que influye en el **consumo** y la **inversión** y, finalmente, en la **producción y el empleo**.

```
BCCR mueve la TPM → tasa de interés → crédito → consumo e inversión → producción y empleo → precios
```

## 5.4 Política monetaria: la Tasa de Política Monetaria (TPM) 🇨🇷

> **TPM:** tasa de referencia del BCCR. **Al subirla** encarece el crédito y **frena la inflación**; **al bajarla** abarata el crédito y **estimula la actividad**.

| Periodo | Movimiento | Por qué |
|---|---|---|
| **2022–2023** | **Alza fuerte**, hasta cerca del **9 %** | Inflación de **8,28 %** en 2022 |
| **Octubre 2024** | **Distensión** a **4,00 %** | Inflación ya controlada |
| **Diciembre 2025** | **Nuevo recorte** a **3,25 %** | **Inflación negativa** |

> 💡 **Lectura macro:** la TPM se mueve en función de la **inflación esperada**. En 2025, con precios cayendo, el BCCR relajó su política para **sostener el crecimiento sin arriesgar la meta de inflación**.

### Fiscal vs. monetaria: quién hace qué

| | **Política FISCAL** | **Política MONETARIA** |
|---|---|---|
| **Quién** | Gobierno (Hacienda, Asamblea) | Banco Central (BCCR) |
| **Herramientas** | Gasto público e impuestos | TPM y oferta monetaria |
| **Expansiva** | Más gasto / menos impuestos | Bajar la TPM |
| **Contractiva** | Menos gasto / más impuestos | Subir la TPM |
| **Límite en CR** | Regla fiscal (Ley 9635) | Meta de inflación 3 % ± 1 |

---

# PARTE VI · Problemas macroeconómicos

## 6.1 El desempleo

> **Desempleo:** personas **en edad de trabajar** que **buscan empleo activamente** y **no lo encuentran**.

```
Tasa de desempleo = desempleados / población económicamente activa (PEA)
```

| Tipo | Causa | Ejemplo |
|---|---|---|
| **Friccional** | **Transición normal** entre un empleo y otro; suele ser breve | Una programadora que renunció y busca un puesto mejor |
| **Estructural** | **Desajuste** entre las destrezas de los trabajadores y las que pide el mercado | Cajeros reemplazados por sistemas de autopago |
| **Cíclico** | Aumenta en las **recesiones** cuando cae la demanda agregada | Despidos masivos durante la pandemia de 2020 |
| **Estacional** | Ligado a **actividades de temporada** | Recolectores de café fuera de cosecha; guías en temporada baja |

> 🔑 **Mnemotecnia:** **F**riccional = **F**ase de cambio · **E**structural = **E**specialización que no calza · **C**íclico = **C**risis · **E**stacional = **E**stación del año.

**Consecuencias:** pérdida de producción, deterioro del ingreso familiar, costo social y fiscal.

### El mercado laboral costarricense 🇨🇷 (2025)

| Indicador | Valor |
|---|---|
| Tasa de desempleo (IV trimestre 2025) | **6,3 %** |
| Empleo informal sobre el total | **37,8 %** |
| Tasa neta de participación laboral | **54,5 %** |

> ⭐ **Cómo leerlas:** el desempleo es de los más bajos en años, **pero** la informalidad sigue alta (más de un tercio trabaja sin protección social plena). Además, la **participación laboral cayó**: parte del descenso del desempleo se explica por **personas que dejaron de buscar trabajo**, no solo por más empleo.

> ⚠️ **Error frecuente:** quien deja de buscar trabajo **no cuenta como desempleado**: sale de la PEA. Por eso el desempleo puede bajar sin que se cree un solo empleo.

## 6.2 La inflación

> **Inflación:** aumento **generalizado y sostenido** del nivel de precios. Se mide con el **Índice de Precios al Consumidor (IPC)**.

| Causa | Mecanismo |
|---|---|
| **De demanda** | La demanda crece más rápido que la capacidad de producción ("demasiado dinero tras pocos bienes") |
| **De costos** | Suben los costos de producción —salarios, energía, importaciones— y **se trasladan a los precios** |
| **Monetaria** | **Exceso de emisión de dinero** por encima del crecimiento real de la economía |

> **Deflación:** el fenómeno inverso, **caída sostenida de precios**. También trae riesgos: las personas **aplazan compras** y las empresas **frenan la inversión**.

> ⚠️ **Error frecuente:** que suba el precio de un solo producto **no es inflación**. Tiene que ser **generalizado** (muchos precios) y **sostenido** (en el tiempo).

### De la crisis inflacionaria a la deflación 🇨🇷

| Año | Inflación (IPC) | Lectura |
|---|---|---|
| 2021 | 1,73 % | |
| **2022** | **8,28 %** | **Pico** por choques globales (energía y alimentos) → el BCCR sube la TPM |
| 2023 | 0,53 % | Normalización |
| 2024 | −0,26 % | Deflación → el BCCR baja la TPM |
| **2025** | **−1,23 %** | La segunda inflación más baja de la década |

> Meta del BCCR: **3 % ± 1 punto porcentual** → en 2024 y 2025 la inflación quedó **por debajo** del rango meta.

## 6.3 Los ciclos económicos

La economía **no crece de forma constante**: alterna fases de expansión y contracción alrededor de su **tendencia de largo plazo**.

```
PIB ▲            AUGE (pico)
    │             ╱‾‾╲                    ╱‾‾
    │  EXPANSIÓN ╱    ╲  RECESIÓN       ╱  EXPANSIÓN
    │          ╱        ╲             ╱
    │ ╱‾‾╲   ╱            ╲         ╱
    │╱    ╲╱                ╲_____╱
    │                    RECUPERACIÓN (fondo)
    └──────────────────────────────────────► tiempo
```

| Fase | Qué ocurre |
|---|---|
| **Expansión** | Crece el PIB, sube el empleo y la inversión; aumenta la confianza |
| **Auge (pico)** | La economía opera cerca de su máximo; pueden surgir **presiones inflacionarias** |
| **Recesión** | Cae la producción y el empleo durante **al menos dos trimestres seguidos** |
| **Recuperación** | La actividad **toca fondo** y comienza a repuntar |

> ⭐ **Políticas contracíclicas:** la política fiscal y monetaria buscan **suavizar el ciclo**: **estimular en las recesiones** y **moderar en los auges**.
>
> 🇨🇷 La pandemia de 2020 fue una recesión profunda; 2021-2023, la recuperación.

## 6.4 El comercio exterior de Costa Rica

**Importaciones (M):** compras al exterior. **Exportaciones (X):** ventas al exterior. Costa Rica es una **economía pequeña y muy abierta**.

| Indicador | Valor |
|---|---|
| Exportaciones totales 2025 | **US$35 243 millones** (+11 %) |
| Aporte de los dispositivos médicos | **31 %** del total |
| Posición mundial en dispositivos médicos | **10.º exportador** (1.º per cápita) |

| **Estrategias** | **Retos** |
|---|---|
| Zonas francas y atracción de IED | **Alta concentración** en pocos productos y mercados (EE. UU.) |
| Tratados de libre comercio | **Volatilidad del tipo de cambio** |
| Diversificación hacia manufactura avanzada y servicios de alto valor | **Dualidad** entre zonas francas y régimen definitivo |
| | Tensiones comerciales globales |

---

# PARTE VII · Consolidación

## 📐 Fórmulas en una hoja

| Concepto | Fórmula |
|---|---|
| PIB (gasto) | PIB = C + I + G + (X − M) |
| PIB (ingreso) | PIB = W + R + i + B |
| PIB (valor agregado) | PIB = Σ valor agregado |
| Deflactor | (PIB nominal ÷ PIB real) × 100 |
| Función consumo | C = C₀ + c · Yd |
| Función ahorro | S = −C₀ + (1 − c) · Yd |
| PMgC | ΔC ÷ ΔYd (entre 0 y 1) |
| Relación de propensiones | PMgC + PMgS = 1 |
| Equilibrio (2 sectores) | Y = C + I  ⇔  S = I |
| Multiplicador | k = 1 ÷ (1 − PMgC) = 1 ÷ PMgS |
| Tasa de desempleo | desempleados ÷ PEA |

## 🇨🇷 Costa Rica en 12 cifras

| Dato | Valor | Dato | Valor |
|---|---|---|---|
| PIB nominal 2025 | ≈ ₡52 billones | Deuda / PIB 2025 | 60,4 % |
| Crecimiento real 2023 | 5,1 % | Déficit financiero 2025 | 3,4 % |
| Crecimiento 2025 | ≈ 3,6 % | Intereses de la deuda | 4,4 % del PIB |
| Exportaciones / PIB | 34 % | Desempleo IV-2025 | 6,3 % |
| Inflación 2022 | 8,28 % | Informalidad | 37,8 % |
| Inflación 2025 | −1,23 % | TPM (dic. 2025) | 3,25 % |

## 🧠 La macroeconomía en una frase

> El **PIB** mide cuánto produce el país; esa producción depende del **consumo**, el **ahorro** y la **inversión**, amplificados por el **multiplicador**. Cuando la economía se desvía —por **desempleo**, **inflación** o las fases del **ciclo**—, el gobierno usa la **política fiscal** (gasto e impuestos) y el Banco Central la **política monetaria** (la TPM) para estabilizarla, cuidando la **sostenibilidad de la deuda**.

## 📖 Glosario exprés

| Término | Definición en una línea |
|---|---|
| **Macroeconomía** | Estudio de la economía como un todo a través de grandes agregados |
| **PIB** | Valor de mercado de los bienes y servicios finales producidos dentro de un país en un período |
| **Bien intermedio** | Insumo que se incorpora a otro bien; no se cuenta para evitar la doble contabilización |
| **PIB nominal** | PIB a precios corrientes |
| **PIB real** | PIB a precios constantes de un año base |
| **Deflactor del PIB** | Índice del nivel general de precios de todo lo producido |
| **Consumo** | Gasto de los hogares en bienes y servicios; el componente más grande |
| **Consumo autónomo (C₀)** | Lo que se consume aun sin ingreso |
| **Ingreso disponible (Yd)** | Ingreso de los hogares después de impuestos |
| **PMgC** | Fracción de cada colón adicional que se consume |
| **PMgS** | Fracción de cada colón adicional que se ahorra |
| **Inversión** | Gasto de las empresas en bienes de capital; el componente más volátil |
| **Multiplicador** | Veces que crece el ingreso ante un aumento del gasto autónomo |
| **Política fiscal** | Uso del gasto y los impuestos para influir en la economía |
| **Déficit fiscal** | Gasto total mayor que el ingreso total |
| **Regla fiscal** | Límite legal al crecimiento del gasto según el nivel de deuda (Ley 9635) |
| **Dinero** | Activo aceptado de forma general como medio de pago |
| **Reservas fraccionarias** | Sistema en que los bancos prestan una parte de los depósitos y guardan el resto |
| **M1 / M2** | Efectivo + depósitos a la vista / M1 + depósitos de ahorro a plazo |
| **TPM** | Tasa de referencia del BCCR |
| **Desempleo** | Personas en edad de trabajar que buscan empleo y no lo encuentran |
| **PEA** | Población económicamente activa: ocupados más desempleados |
| **Inflación** | Aumento generalizado y sostenido del nivel de precios |
| **Deflación** | Caída sostenida del nivel de precios |
| **IPC** | Índice de Precios al Consumidor, con el que se mide la inflación |
| **Recesión** | Caída de la producción y el empleo durante al menos dos trimestres seguidos |
| **Política contracíclica** | Estimular en las recesiones y moderar en los auges |
| **IED** | Inversión extranjera directa |

## ⚠️ Los 10 errores que más se cobran en examen

1. Pensar que el PIB mide lo que producen **los nacionales**: mide lo producido **dentro del territorio**.
2. Sumar bienes intermedios y caer en la **doble contabilización**.
3. Leer crecimiento en el **PIB nominal** cuando solo subieron los precios.
4. Confundir la **PMgC** (fracción del colón *adicional*) con el consumo total.
5. Olvidar que **PMgC + PMgS = 1** al calcular el multiplicador.
6. Creer que un multiplicador mayor viene de **más ahorro**: es al revés, viene de **más consumo**.
7. Llamar **inversión** a comprar acciones: en macro eso es ahorro.
8. Confundir política **fiscal** (gobierno) con **monetaria** (Banco Central).
9. Creer que **bajar la TPM** frena la inflación: la frena **subirla**.
10. Suponer que una baja del desempleo **siempre** significa más empleo: puede deberse a que la gente dejó de buscar.

---

# 🧪 AUTOEVALUACIÓN · 60 preguntas de selección única

**Instrucciones:** responde todo **sin consultar el resumen**. Anota tus respuestas y solo después revisa la clave. Si fallas una, vuelve a la sección correspondiente y reinténtala al día siguiente.

> 🎯 **Este quiz no se puede adivinar por patrones:** las respuestas correctas están repartidas exactamente **15 A · 15 B · 15 C · 15 D**, nunca se repite la misma letra más de dos veces seguidas, y las opciones tienen longitud similar (la correcta no es sistemáticamente la más larga ni la más detallada). Solo queda saber la materia.

> **Calificación:** 54–60 ✅ dominio · 44–53 👍 bien, repasa los fallos · 30–43 ⚠️ repasa los bloques flojos · <30 🔁 relee la guía completa

---

### Bloque 1 · Macroeconomía y PIB (1–14)

**1.** La macroeconomía estudia:
- A) La forma en que cada empresa fija el precio y la cantidad de un producto
- B) Las decisiones de inversión de cada familia dentro del sistema financiero
- C) El comportamiento de cada consumidor al decidir qué bienes compra
- D) La economía como un todo, mediante agregados como producción, empleo y precios

**2.** ¿Cuál es una pregunta típica de la macroeconomía?
- A) ¿Por qué crece o se contrae la economía de un país?
- B) ¿Cuánto debe producir una empresa de un bien específico?
- C) ¿Qué precio conviene cobrar por un servicio de software?
- D) ¿Cuántos trabajadores debe contratar una fábrica pequeña?

**3.** El Producto Interno Bruto (PIB) se define como:
- A) La cantidad física de bienes producidos por empresas nacionales dentro y fuera del país
- B) El valor de mercado de los bienes y servicios finales producidos dentro de un país en un período
- C) El valor de mercado de las exportaciones de bienes y servicios de un país durante un período
- D) El valor de mercado de los bienes intermedios y finales vendidos por los nacionales en un año

**4.** ¿Por qué no se incluyen los bienes intermedios en el cálculo del PIB?
- A) Porque se producen siempre fuera del país y forman parte de la producción extranjera
- B) Para evitar la doble contabilización, pues su valor ya está dentro del bien final
- C) Porque no tienen un valor de mercado y no pueden expresarse en unidades monetarias
- D) Porque su precio lo fija el gobierno y no refleja las condiciones del mercado

**5.** Una empresa alemana produce equipo médico en una zona franca de Costa Rica. Esa producción:
- A) Se incluye en el PIB de Costa Rica, porque se produce dentro del territorio nacional
- B) Se incluye solo la parte vendida en Costa Rica, y no la que se exporta al exterior
- C) Se excluye del PIB de Costa Rica, porque el propietario de la empresa es de nacionalidad extranjera
- D) Se reparte en partes iguales entre el PIB de Costa Rica y el PIB de Alemania

**6.** Expresar el PIB en valor de mercado permite principalmente:
- A) Excluir de forma automática los bienes intermedios del cálculo
- B) Eliminar el efecto de la inflación sobre la producción del país
- C) Medir el bienestar y el reparto de la riqueza entre los hogares
- D) Sumar bienes muy distintos con una misma unidad de medida

**7.** La fórmula PIB = C + I + G + (X − M) corresponde al:
- A) Enfoque del valor agregado
- B) Enfoque del gasto
- C) Enfoque del ingreso
- D) Enfoque monetario

**8.** El enfoque del ingreso calcula el PIB sumando:
- A) Consumo, inversión, gasto público y exportaciones netas
- B) Salarios, rentas, intereses y ganancias
- C) Impuestos, tasas, multas y utilidades públicas
- D) El valor añadido en cada etapa de la producción

**9.** ¿Por qué los tres enfoques de cálculo del PIB deben dar el mismo resultado?
- A) Porque todo lo que se produce se gasta y se convierte en ingreso para alguien
- B) Porque las exportaciones del país son siempre iguales a sus importaciones
- C) Porque los tres enfoques excluyen el consumo y solo miden la inversión total
- D) Porque el Banco Central ajusta las cifras para que coincidan al cierre

**10.** ¿Qué diferencia al PIB real del PIB nominal?
- A) El real usa precios corrientes del año y por eso incluye el efecto de la inflación
- B) El real excluye los servicios e incluye solo los bienes físicos producidos en el país
- C) El real se obtiene restando al nominal el valor total de las importaciones del año
- D) El real usa precios constantes de un año base y aísla el efecto de los precios

**11.** Si el PIB nominal aumenta 8 % y los precios suben también 8 %, el PIB real creció:
- A) 16 %
- B) 8 %
- C) 4 %
- D) 0 %

**12.** Si el PIB nominal es ₡1 200 y el PIB real es ₡1 000, el deflactor del PIB es:
- A) 1,2
- B) 83,3
- C) 120
- D) 20

**13.** Según el material, la desaceleración del crecimiento de Costa Rica en 2025 se explica por:
- A) Un alza fuerte de la tasa de política monetaria y una inflación cercana al 8,28 % anual
- B) Un menor consumo de los hogares y la caída de exportaciones de servicios y turismo
- C) El cierre de zonas francas y la salida de las empresas de dispositivos médicos
- D) Una caída de la inversión pública tras la eliminación de la regla fiscal durante 2025

**14.** Que la producción no registrada y el trabajo del hogar queden fuera del PIB corresponde a la limitación:
- A) No mide el bienestar
- B) No mide la distribución de la riqueza
- C) Ignora el ambiente
- D) Excluye la economía informal


---

### Bloque 2 · Modelo de dos sectores (15–31)

**15.** El modelo de una economía de dos sectores incluye:
- A) Solo hogares y empresas, sin gobierno ni sector externo
- B) Hogares y sector externo, sin empresas ni gobierno
- C) Hogares, empresas y gobierno, sin el sector externo
- D) Empresas y gobierno, sin hogares ni sector externo

**16.** En el flujo circular de dos sectores, la filtración y la inyección son, respectivamente:
- A) El ahorro, que sale del flujo, y la inversión, que lo devuelve
- B) El consumo, que sale del flujo, y los salarios, que lo devuelven
- C) La inversión, que sale del flujo, y el ahorro, que lo devuelve
- D) Los impuestos, que salen del flujo, y el gasto, que lo devuelve

**17.** El determinante principal del consumo es:
- A) Las expectativas sobre el futuro
- B) El ingreso disponible
- C) La riqueza acumulada
- D) La tasa de interés

**18.** Una tasa de interés alta afecta al consumo porque:
- A) Solo afecta a la inversión y nunca al consumo
- B) Aumenta el ingreso disponible y eleva el consumo
- C) Abarata el crédito y estimula el consumo a plazos
- D) Encarece el crédito y frena el consumo a plazos

**19.** En la función consumo C = C₀ + c · Yd, el término C₀ representa:
- A) El consumo máximo que permite el ingreso disponible del hogar
- B) La parte del ingreso disponible que los hogares ahorran
- C) El consumo autónomo: lo que se gasta aun sin ingreso
- D) El consumo que depende de la tasa de interés

**20.** Un hogar recibe ₡200 000 adicionales y gasta ₡150 000 de ellos. Su PMgC es:
- A) 0,50
- B) 0,75
- C) 0,25
- D) 1,33

**21.** La propensión marginal a consumir toma valores:
- A) Entre 0 y 1
- B) Exactamente iguales a 1
- C) Mayores que 1
- D) Menores que 0

**22.** Si la PMgC de una economía es 0,85, la PMgS es:
- A) 0,05
- B) 0,85
- C) 0,15
- D) 1,15

**23.** Según el material, el ahorro es importante porque:
- A) Reduce la demanda agregada y por eso siempre perjudica el crecimiento del país
- B) Permite al Banco Central emitir más moneda sin generar inflación en la economía
- C) Es la fuente de la inversión, que sostiene el crecimiento de largo plazo
- D) Supera al consumo como el componente más grande de la demanda agregada

**24.** En macroeconomía, la inversión (I) es:
- A) El gasto del gobierno en salarios, pensiones y transferencias a los hogares
- B) La compra de acciones y bonos por parte de las familias en la bolsa de valores
- C) El gasto de los hogares en bienes duraderos, como autos y electrodomésticos
- D) El gasto de las empresas en bienes de capital, como maquinaria y equipo

**25.** La inversión es el componente más volátil de la demanda porque:
- A) Depende en gran medida de las expectativas de ganancia futura
- B) No responde a la tasa de interés ni al nivel de la demanda
- C) Solo la realizan empresas extranjeras en zonas francas
- D) La fija cada año el Ministerio de Hacienda en el presupuesto

**26.** Que Costa Rica capte cerca del 52 % de las nuevas inversiones en dispositivos médicos de América Latina se asocia con el determinante:
- A) Tasa de interés
- B) Ingreso de hogares
- C) Nivel de demanda
- D) Clima de negocios

**27.** La condición de equilibrio de una economía de dos sectores es:
- A) Y = C − I, lo que equivale a S = C
- B) Y = C + I + G, lo que equivale a S = G
- C) Y = C + I, lo que equivale a S = I
- D) Y = S + I, lo que equivale a C = I

**28.** Si el gasto planeado supera a la producción, en el modelo de dos sectores:
- A) El gobierno sube los impuestos para frenar el gasto planeado
- B) Las empresas amplían la producción hasta restablecer el equilibrio
- C) Las empresas reducen la producción hasta restablecer el equilibrio
- D) Los hogares aumentan el ahorro hasta igualarlo con el consumo

**29.** Si la PMgC es 0,75, el multiplicador (k) es:
- A) 1,33
- B) 0,25
- C) 7,5
- D) 4

**30.** Con una PMgC de 0,80, una inversión nueva de ₡2 000 puede elevar el ingreso hasta en:
- A) ₡10 000
- B) ₡1 600
- C) ₡2 500
- D) ₡400

**31.** ¿Qué relación existe entre la PMgC y el multiplicador?
- A) El multiplicador no depende de la PMgC
- B) El multiplicador siempre vale 1
- C) A mayor PMgC, mayor multiplicador
- D) A mayor PMgC, menor multiplicador


---

### Bloque 3 · Gobierno y política fiscal (32–38)

**32.** La política fiscal es:
- A) La regulación de los bancos comerciales y de sus reservas fraccionarias
- B) El uso del gasto público y los impuestos para influir en la economía
- C) El control de la oferta monetaria y la tasa de interés por el Banco Central
- D) El conjunto de tratados comerciales que un país firma con sus socios externos

**33.** La CCSS, el ICE y las universidades públicas forman parte de:
- A) Las instituciones autónomas
- B) El Gobierno Central
- C) Las empresas del sector privado regulado
- D) Los gobiernos locales

**34.** El IVA del 13 % es un ejemplo de:
- A) Ingreso tributario
- B) Gasto corriente
- C) Financiamiento
- D) Ingreso no tributario

**35.** La construcción de un hospital público se clasifica como:
- A) Gasto corriente
- B) Pago de intereses
- C) Ingreso no tributario
- D) Gasto de capital

**36.** Una política fiscal expansiva consiste en:
- A) Más gasto o menos impuestos: estimula la demanda, pero puede aumentar el déficit
- B) Más gasto o más impuestos: enfría la economía y ordena las finanzas públicas
- C) Menos gasto o menos impuestos: frena la demanda sin ningún efecto sobre el déficit
- D) Menos gasto o más impuestos: estimula la demanda y al mismo tiempo reduce el déficit

**37.** ¿Cuál de los siguientes es uno de los cuatro objetivos de la política económica vistos en clase?
- A) Desempleo igual a cero
- B) Superávit fiscal permanente
- C) Equilibrio externo
- D) Inflación igual a cero

**38.** Que la deuda del Gobierno Central superara el 60 % del PIB en 2025 implica que:
- A) Se activa el tramo más estricto de la regla fiscal y se limita el gasto corriente
- B) El gobierno no puede emitir nueva deuda interna ni externa por tres años
- C) El Banco Central debe subir la tasa de política monetaria hasta cerca del 9 %
- D) Se suspende la regla fiscal para permitir más gasto corriente y estimular la economía


---

### Bloque 4 · Dinero y política monetaria (39–47)

**39.** ¿Qué función del dinero erosiona principalmente la inflación?
- A) Medio de cambio
- B) Unidad de cuenta
- C) Depósito de valor
- D) Instrumento de crédito

**40.** Que el dinero permita expresar y comparar el precio de todos los bienes en una misma medida corresponde a su función de:
- A) Reserva internacional
- B) Medio de cambio
- C) Depósito de valor
- D) Unidad de cuenta

**41.** Los bancos comerciales crean dinero bancario mediante:
- A) La fijación de la tasa de política monetaria según la inflación que se espera
- B) La emisión de billetes y monedas que les autoriza el Banco Central cada trimestre
- C) Las reservas fraccionarias: prestan una parte de los depósitos y guardan el resto
- D) La compra de reservas internacionales para respaldar los depósitos del público

**42.** La meta de inflación del Banco Central de Costa Rica es:
- A) 2 % ± 0,5 puntos porcentuales
- B) 5 % ± 2 puntos porcentuales
- C) 3 % ± 1 punto porcentual
- D) 0 % ± 1 punto porcentual

**43.** ¿Cuál de las siguientes NO es una función del Banco Central de Costa Rica?
- A) Captar depósitos del público y otorgar crédito a hogares
- B) Administrar las reservas internacionales del país
- C) Emitir la moneda nacional y regular la oferta monetaria
- D) Velar por el funcionamiento eficiente del sistema nacional de pagos

**44.** El agregado monetario M1 está formado por:
- A) Efectivo más créditos otorgados por los bancos
- B) Efectivo más depósitos de ahorro a plazo
- C) Depósitos a la vista más reservas internacionales
- D) Efectivo más depósitos a la vista

**45.** Los tres motivos de la demanda de dinero son:
- A) Consumo, ahorro e inversión
- B) Friccional, estructural y cíclico
- C) Transacción, precaución y especulación
- D) Medio de cambio, unidad de cuenta y depósito de valor

**46.** Según el material, el precio del dinero es:
- A) El tipo de cambio
- B) La inflación
- C) La tasa de interés
- D) El deflactor

**47.** En diciembre de 2025 el BCCR bajó la TPM a 3,25 % porque:
- A) El desempleo superó el 10 % a causa de una recesión de más de dos trimestres
- B) La inflación era negativa y buscaba sostener el crecimiento sin arriesgar la meta
- C) La deuda superó el 60 % del PIB y la regla fiscal le exigía bajar la tasa de política
- D) La inflación había subido al 8,28 % y buscaba abaratar el crédito para los hogares


---

### Bloque 5 · Problemas macroeconómicos (48–60)

**48.** El desempleo se define como:
- A) Las personas que dejaron de buscar empleo porque ya no esperan encontrarlo
- B) Las personas en edad de trabajar que buscan empleo activamente y no lo encuentran
- C) Las personas ocupadas que trabajan sin protección social plena en la economía informal
- D) Todas las personas en edad de trabajar que no tienen un empleo formal y registrado

**49.** La tasa de desempleo se calcula como:
- A) Ocupados ÷ población económicamente activa
- B) Informales ÷ total de personas ocupadas
- C) Desempleados ÷ población económicamente activa
- D) Desempleados ÷ población total en edad de trabajar

**50.** Una programadora renuncia para buscar un puesto mejor y pasa tres semanas buscando. Es desempleo:
- A) Friccional
- B) Cíclico
- C) Estructural
- D) Estacional

**51.** Cajeros de supermercado quedan sin trabajo porque se instalan sistemas de autopago y sus destrezas ya no se demandan. Es desempleo:
- A) Estacional
- B) Estructural
- C) Friccional
- D) Cíclico

**52.** Durante una recesión cae la demanda agregada y muchas empresas despiden personal. Es desempleo:
- A) Estacional
- B) Estructural
- C) Friccional
- D) Cíclico

**53.** Según el material, ¿cómo debe interpretarse la baja del desempleo en Costa Rica a 6,3 % en 2025?
- A) La informalidad cayó por debajo del 10 % y eso redujo el desempleo total
- B) El descenso se debe solo a la creación de empleos formales con protección
- C) La participación laboral subió y absorbió a todas las personas desempleadas
- D) Parte del descenso se debe a que algunas personas dejaron de buscar trabajo

**54.** La inflación se define como:
- A) Un aumento del precio de un solo bien durante un mes
- B) Un aumento del tipo de cambio del colón frente al dólar
- C) Un aumento generalizado y sostenido del nivel de precios
- D) Una caída generalizada y sostenida del nivel de precios

**55.** Suben los precios de la energía y los salarios, y las empresas trasladan ese aumento a los precios finales. Es inflación:
- A) Monetaria
- B) De costos
- C) Estacional
- D) De demanda

**56.** Según el material, un riesgo de la deflación es que:
- A) El Banco Central se vea obligado a subir la tasa de política monetaria
- B) El dinero pierda poder de compra con rapidez en poco tiempo
- C) Las personas aplacen compras y las empresas frenen la inversión
- D) Las exportaciones aumenten y generen un exceso de demanda

**57.** La fase del ciclo económico en que la producción y el empleo caen durante al menos dos trimestres seguidos es:
- A) La recesión
- B) La expansión
- C) El auge
- D) La recuperación

**58.** Una política contracíclica consiste en:
- A) Estimular la economía en los auges y moderarla en las recesiones
- B) Estimular la economía en las recesiones y moderarla en los auges
- C) Mantener el mismo nivel de gasto sin importar la fase del ciclo
- D) Subir los impuestos en todas las fases para reducir la deuda

**59.** En 2025, los dispositivos médicos aportaron aproximadamente qué porcentaje de las exportaciones totales de Costa Rica:
- A) 11 %
- B) 31 %
- C) 34 %
- D) 52 %

**60.** ¿Cuál de los siguientes es uno de los retos del sector exportador costarricense según el material?
- A) Prohibición legal de atraer inversión extranjera directa a las zonas francas
- B) Ausencia de tratados de libre comercio con sus principales socios comerciales
- C) Baja participación de la manufactura avanzada en las exportaciones
- D) Alta concentración en pocos productos y en pocos mercados, como Estados Unidos

---

## 🔑 Clave de respuestas y explicaciones

| # | Resp. | Por qué |
|---|---|---|
| 1 | **D** | La macro mira el bosque (los agregados); las otras tres opciones describen decisiones individuales, que son terreno de la micro. |
| 2 | **A** | Las otras tres preguntas se refieren a una empresa o un mercado concreto: son preguntas micro. |
| 3 | **B** | Tres palabras clave: finales (no intermedios), dentro del país (no importa el dueño) y valor de mercado (en dinero). |
| 4 | **B** | Si el grano de café vale ₡1 000 y la taza ₡3 000, sumar ambos contaría dos veces el grano. |
| 5 | **A** | El PIB mide la producción en el territorio sin importar la nacionalidad del dueño. |
| 6 | **D** | No se pueden sumar bananos con cirugías, pero sí sus valores en colones. Eliminar la inflación es tarea del PIB real. |
| 7 | **B** | Suma lo que gastan hogares (C), empresas (I), gobierno (G) y el resto del mundo en términos netos (X − M). |
| 8 | **B** | PIB = W + R + i + B: lo que reciben los factores de producción. |
| 9 | **A** | Producción, gasto e ingreso son tres miradas del mismo flujo circular. |
| 10 | **D** | El nominal usa precios corrientes y puede inflarse solo por la inflación; el real mide el verdadero crecimiento. |
| 11 | **D** | Todo el aumento fue precio, no cantidad. Es el caso de un país con inflación como la de Costa Rica en 2022 (8,28 %). |
| 12 | **C** | Deflactor = (1 200 ÷ 1 000) × 100 = 120. El 83,3 sale de invertir la división; el 1,2 olvida multiplicar por 100. |
| 13 | **B** | En 2025 la inflación fue negativa y la TPM bajó; las zonas francas y los dispositivos médicos siguieron creciendo. |
| 14 | **D** | En Costa Rica la informalidad ronda el 37,8 %, lo que deja fuera una porción importante de la actividad. |
| 15 | **A** | Se omiten gobierno y comercio exterior para aislar la relación consumo–ahorro–inversión. |
| 16 | **A** | El ingreso no consumido se ahorra (sale) y regresa cuando las empresas lo usan para invertir. Los impuestos no existen en este modelo. |
| 17 | **B** | Los cuatro son determinantes, pero el material señala al ingreso disponible como el factor principal. |
| 18 | **D** | Comprar a crédito sale más caro, así que los hogares posponen compras. |
| 19 | **C** | Es el mínimo de subsistencia que se consume aunque el ingreso sea cero. |
| 20 | **B** | PMgC = ΔC ÷ ΔYd = 150 000 ÷ 200 000 = 0,75. El 0,25 es la PMgS; el 1,33 invierte la división. |
| 21 | **A** | De cada colón adicional se consume una parte y se ahorra el resto: 0 < c < 1. |
| 22 | **C** | PMgC + PMgS = 1, así que PMgS = 1 − 0,85 = 0,15. |
| 23 | **C** | Sin ahorro no hay inversión sostenible, y sin inversión no hay crecimiento de largo plazo. |
| 24 | **D** | Comprar acciones es ahorro, no inversión. Inversión es aumentar la capacidad de producir. |
| 25 | **A** | Las expectativas cambian rápido: un cambio de ánimo empresarial mueve mucho la inversión. |
| 26 | **D** | Estabilidad, reglas claras e incentivos atraen la inversión extranjera. El ingreso disponible determina el consumo, no la inversión. |
| 27 | **C** | La producción iguala al gasto planeado; como Y = C + S, eso implica S = I. G no existe en el modelo de dos sectores. |
| 28 | **B** | Si se demanda más de lo producido, los inventarios bajan y las empresas producen más. |
| 29 | **D** | k = 1 ÷ (1 − 0,75) = 1 ÷ 0,25 = 4. El 1,33 sale de dividir entre la PMgC en vez de la PMgS. |
| 30 | **A** | k = 1 ÷ 0,20 = 5; 5 × 2 000 = ₡10 000. El ₡1 600 es solo la primera ronda de gasto. |
| 31 | **C** | Si se consume más de cada colón, el dinero rebota más veces antes de filtrarse al ahorro. |
| 32 | **B** | La fiscal la ejerce el gobierno; la monetaria (oferta de dinero y TPM), el Banco Central. |
| 33 | **A** | Tienen autonomía de gestión, a diferencia de los ministerios (Gobierno Central) y las municipalidades. |
| 34 | **A** | Es un impuesto. Las tasas, multas y utilidades de empresas públicas son ingresos no tributarios. |
| 35 | **D** | Es inversión pública. Los salarios y las pensiones son gasto corriente. |
| 36 | **A** | Expandir es inyectar demanda. Menos gasto o más impuestos describe la política contractiva. |
| 37 | **C** | Los cuatro objetivos son crecimiento sostenido, pleno empleo, estabilidad de precios y equilibrio externo. Pleno empleo no significa desempleo cero. |
| 38 | **A** | La Ley 9635 impone un tope severo al crecimiento del gasto corriente cuando la deuda supera el 60 % del PIB. |
| 39 | **C** | Con inflación, el dinero guardado compra menos en el futuro: pierde su capacidad de conservar poder de compra. |
| 40 | **D** | Medio de cambio es usarlo para pagar; depósito de valor, guardarlo para el futuro. |
| 41 | **C** | Solo el BCCR emite moneda y fija la TPM; los bancos comerciales crean dinero al prestar. |
| 42 | **C** | Es decir, un rango entre 2 % y 4 %. |
| 43 | **A** | Captar depósitos y prestar es la función de los bancos comerciales, no del BCCR. |
| 44 | **D** | M2 es M1 más los depósitos de ahorro a plazo. |
| 45 | **C** | Se demanda dinero para comprar, para imprevistos y según la tasa de interés. La tercera opción son las funciones del dinero, no los motivos. |
| 46 | **C** | El equilibrio entre oferta y demanda de dinero determina la tasa de interés, que luego influye en consumo e inversión. |
| 47 | **B** | Con precios cayendo, el BCCR relajó su política. El 8,28 % fue la inflación de 2022, cuando subió la TPM. |
| 48 | **B** | Clave: buscar activamente. Quien dejó de buscar sale de la PEA y no cuenta como desempleado. |
| 49 | **C** | El denominador es la PEA (ocupados más desempleados), no la población total. |
| 50 | **A** | Es una transición normal y breve entre un empleo y otro. |
| 51 | **B** | Hay un desajuste entre las destrezas de los trabajadores y las que pide el mercado. |
| 52 | **D** | Sube en las recesiones y baja en las expansiones: sigue al ciclo económico. |
| 53 | **D** | La participación laboral cayó y la informalidad sigue en 37,8 %: no todo el descenso es más empleo. |
| 54 | **C** | Debe ser generalizado (muchos precios) y sostenido (en el tiempo). La caída sostenida es la deflación. |
| 55 | **B** | La de demanda nace de gastar más de lo que se puede producir; la monetaria, de emitir dinero en exceso. |
| 56 | **C** | Si los precios bajarán mañana, conviene esperar para comprar. Perder poder de compra es el problema de la inflación. |
| 57 | **A** | En el auge la economía opera cerca de su máximo; en la recuperación toca fondo y empieza a repuntar. |
| 58 | **B** | Va en contra del ciclo para suavizarlo. |
| 59 | **B** | El 52 % es la cuota de inversiones en dispositivos médicos captadas en la región; el 34 %, el peso de las exportaciones en el PIB; el 11 %, el crecimiento de las exportaciones. |
| 60 | **D** | Los tratados, la manufactura avanzada y la IED son precisamente sus estrategias, no sus retos. |
---

### 🎯 Diagnóstico por bloque

| Si fallaste en… | Vuelve a… |
|---|---|
| Preguntas 1–14 | Partes I y II · Macroeconomía y PIB (repite el cálculo del deflactor) |
| Preguntas 15–31 | Parte III · Modelo de dos sectores (repite la cadena del multiplicador) |
| Preguntas 32–38 | Parte IV · Gobierno y política fiscal |
| Preguntas 39–47 | Parte V · Dinero, Banco Central y TPM |
| Preguntas 48–60 | Parte VI · Desempleo, inflación, ciclos y comercio exterior |

---

*Fuente del contenido: presentación "Tema 5.3 Macroeconomía" del curso IF-6200 Economía de la Computación (UCR, Sedes Regionales, II Ciclo 2026), con base en Blanco Sáenz (2014) y Mankiw (2017), y datos del BCCR, INEC, Ministerio de Hacienda y PROCOMER al cierre de 2025.*