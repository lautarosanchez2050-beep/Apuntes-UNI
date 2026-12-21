## Finanzas — Tema 1: apalancamiento y riesgo

> **Materiales revisados:** presentación teórica, colección de ejercicios de 2022 y examen de muestra de 2021.  
> La guía explica los conceptos y métodos que aparecen en esos documentos. Los enunciados completos de los ejercicios sirven para practicar; aquí desarrollo ejemplos representativos y las fórmulas para resolverlos.

### 1. La idea central: cómo los costes amplifican los cambios

Una empresa obtiene ingresos por sus operaciones y los financia con recursos propios —capital de los accionistas— y, en su caso, deuda. Dos tipos de costes pueden amplificar las variaciones de los resultados:

- **Costes operativos fijos**, como alquileres o amortizaciones: amplifican el efecto de los cambios en ventas sobre el EBIT.
- **Intereses de la deuda**: amplifican el efecto de los cambios en EBIT sobre el resultado antes de impuestos (EBT) y la rentabilidad de los accionistas.

La cadena de resultados es:

```text
Ventas
  − costes variables
  − costes fijos operativos
  = EBIT
  − intereses
  = EBT
  − impuestos
  = beneficio neto
```

**EBIT** (*Earnings Before Interest and Taxes*) es el beneficio antes de intereses e impuestos.  
**EBT** (*Earnings Before Taxes*) es el beneficio antes de impuestos.

---

## 2. Rentabilidad de los activos y de los accionistas

### ROA: rentabilidad económica

Mide el rendimiento generado por los activos antes de considerar cómo se financiaron:

\[
ROA=\frac{EBIT}{A}
\]

donde \(A\) son los activos totales. En los materiales, activos se financian con deuda \(D\) y patrimonio neto \(E\):

\[
A=D+E
\]

### ROE: rentabilidad financiera antes de impuestos

Mide el rendimiento que corresponde al patrimonio de los accionistas:

\[
ROE=\frac{EBT}{E}=\frac{EBIT-iD}{E}
\]

donde \(i\) es el coste anual de la deuda.

Al reorganizar la expresión:

\[
\boxed{ROE=ROA+\frac{D}{E}(ROA-i)}
\]

Esta es la fórmula central del **apalancamiento financiero** en los ejercicios que piden ROE antes de impuestos.

### Interpretación del apalancamiento financiero

El efecto depende de comparar la rentabilidad de los activos con el coste de la deuda:

| Situación | Efecto de más deuda sobre el ROE |
|---|---|
| \(ROA>i\) | Positivo: la empresa obtiene con los activos más de lo que paga por la deuda |
| \(ROA=i\) | Neutro: la deuda no cambia el ROE |
| \(ROA<i\) | Negativo: la deuda cuesta más que el rendimiento de los activos |

La deuda no aumenta el ROA por sí misma. Puede elevar el ROE cuando el diferencial \(ROA-i\) es positivo, pero también aumenta la variabilidad del rendimiento de los accionistas y la presión de pagar intereses.

### Gráfico conceptual: ROE frente a deuda/patrimonio

Si \(ROA\) e \(i\) permanecen constantes:

\[
ROE=ROA+\frac{D}{E}(ROA-i)
\]

La recta parte de \(ROA\) cuando \(D/E=0\). Su pendiente es \(ROA-i\).

```text
ROE
 ↑
 │                /  ROA > i: pendiente positiva
 │       ROA ───•────────
 │              \
 │               \       ROA < i: pendiente negativa
 └────────────────────────→ D/E
                0
```

---

## 3. Ejemplo de apalancamiento financiero

Una empresa tiene activos por 10.000 €, EBIT de 1.500 € y coste de deuda del 5 %. Por tanto:

\[
ROA=\frac{1.500}{10.000}=15\%
\]

### Sin deuda

\[
D=0,\quad E=10.000,\quad ROE=15\%
\]

### Deuda del 20 % de los activos

\[
D=2.000,\quad E=8.000,\quad \frac DE=0{,}25
\]

\[
ROE=15\%+0{,}25(15\%-5\%)=17{,}5\%
\]

### Deuda del 50 % de los activos

\[
D=5.000,\quad E=5.000,\quad \frac DE=1
\]

\[
ROE=15\%+1(15\%-5\%)=25\%
\]

### Deuda del 80 % de los activos

\[
D=8.000,\quad E=2.000,\quad \frac DE=4
\]

\[
ROE=15\%+4(15\%-5\%)=55\%
\]

El ROE aumenta porque \(ROA>i\), pero el resultado depende de que se mantengan constantes la rentabilidad operativa y el coste de la deuda. En la práctica, más endeudamiento puede encarecer la financiación y elevar el riesgo de insolvencia.

Si el coste de la deuda subiera al 20 %, el diferencial sería negativo:

\[
ROA-i=15\%-20\%=-5\%
\]

Con \(D/E=4\):

\[
ROE=15\%+4(-5\%)=-5\%
\]

La misma deuda que antes elevaba el ROE ahora lo reduce.

### Cuidado con “deuda como porcentaje del pasivo”

Si el enunciado dice que la deuda representa una proporción \(q\) de \(D+E\):

\[
q=\frac{D}{D+E}
\]

esa proporción **no es** directamente \(D/E\). Hay que convertirla:

\[
\boxed{\frac DE=\frac{q}{1-q}}
\]

Por ejemplo, si \(D/(D+E)=80\%\), entonces \(D/E=0{,}8/0{,}2=4\).

---

## 4. Apalancamiento operativo y punto muerto

Definimos:

- \(S\): ventas.
- \(v\): coste variable por unidad.
- \(p\): precio por unidad.
- \(Q\): unidades vendidas.
- \(F\): costes fijos operativos.
- \(m\): margen de contribución porcentual.

\[
S=pQ
\]

\[
\text{Margen de contribución}=S-\text{costes variables}
\]

Si el margen de contribución por unidad es \(p-v\), entonces:

\[
EBIT=(p-v)Q-F
\]

El **punto muerto operativo** es el nivel de ventas o producción para el que EBIT = 0:

\[
\boxed{Q_0=\frac{F}{p-v}}
\]

\[
\boxed{S_0=\frac{F}{m}}
\qquad\text{donde}\qquad
m=\frac{S-\text{costes variables}}{S}
\]

Por debajo del punto muerto, EBIT es negativo; por encima, es positivo.

### Ejemplo del ejercicio TAE

Datos: \(F=60.000€\), \(p=10€\), \(v=4€\). El margen por unidad es \(6€\):

\[
Q_0=\frac{60.000}{10-4}=10.000\text{ unidades}
\]

Ventas de equilibrio:

\[
S_0=10.000\times10=100.000€
\]

Si el EBIT actual es 180.000 €:

\[
180.000=6Q-60.000
\Rightarrow Q=40.000
\]

\[
S=40.000\times10=400.000€
\]

### Grado de apalancamiento operativo (DOL)

Mide cuánto cambia porcentualmente el EBIT ante un cambio porcentual en ventas:

\[
\boxed{DOL=\frac{\%\Delta EBIT}{\%\Delta S}}
\]

Con costes variables proporcionales y costes fijos constantes:

\[
\boxed{DOL=\frac{S-\text{costes variables}}{EBIT}}
=\boxed{\frac{\text{margen de contribución}}{EBIT}}
\]

Para una empresa con un producto:

\[
DOL=\frac{(p-v)Q}{(p-v)Q-F}
\]

**Ejemplo breve:** margen de contribución de 90.000 € y EBIT de 10.000 €:

\[
DOL=9
\]

Un aumento aproximado del 1 % en ventas produciría un aumento del 9 % en EBIT, si la estructura de costes no cambia. Cerca del punto muerto, EBIT es pequeño y el DOL puede ser muy alto.

---

## 5. Apalancamiento financiero y apalancamiento total

### Grado de apalancamiento financiero (DFL)

Mide cuánto cambia porcentualmente el EBT ante un cambio porcentual en EBIT:

\[
\boxed{DFL=\frac{\%\Delta EBT}{\%\Delta EBIT}}
\]

Con intereses fijos:

\[
\boxed{DFL=\frac{EBIT}{EBIT-I}}
=\boxed{\frac{EBIT}{EBT}}
\]

Si \(DFL=4\), una variación del 1 % en EBIT implica aproximadamente una variación del 4 % en EBT, en torno al nivel actual y manteniendo constantes los intereses.

### Grado de apalancamiento total (DTL)

Conecta ventas y EBT:

\[
\boxed{DTL=\frac{\%\Delta EBT}{\%\Delta S}=DOL\times DFL}
\]

**Relación rápida para el examen:**

- DOL vincula **ventas y EBIT**.
- DFL vincula **EBIT y EBT**.
- DTL vincula **ventas y EBT**.

Si \(DOL=DTL\), entonces \(DFL=1\). Con la fórmula \(DFL=EBIT/EBT\), esto ocurre cuando no hay intereses (\(EBT=EBIT\)), bajo las condiciones habituales del modelo.

---

## 6. Riesgo de negocio y riesgo financiero

### Riesgo de negocio

Es la variabilidad del rendimiento operativo de los activos. Depende de la actividad y de las decisiones de inversión y explotación; existe aunque la empresa no tenga deuda.

En los apuntes se mide mediante la desviación media absoluta del ROA. Si las probabilidades de los escenarios \(k\) son \(p_k\):

\[
E(ROA)=\sum_k p_kROA_k
\]

\[
\sigma_{ROA}=\sum_k p_k|ROA_k-E(ROA)|
\]

Esta \(\sigma\) es una **desviación media absoluta**, no la desviación típica estadística.

### Riesgo financiero y riesgo total para el accionista

Con \(D/E\) fijo y coste de deuda constante:

\[
ROE=ROA+\frac DE(ROA-i)
\]

Por tanto:

\[
E(ROE)=E(ROA)+\frac DE(E(ROA)-i)
\]

Y, usando la medida de desviación media absoluta:

\[
\boxed{\sigma_{ROE}=\left(1+\frac DE\right)\sigma_{ROA}}
\]

La parte añadida por la deuda es:

\[
\boxed{\text{Riesgo financiero}=\frac DE\,\sigma_{ROA}}
\]

Así:

\[
\boxed{\text{Riesgo total para el accionista}
=\text{riesgo de negocio}+\text{riesgo financiero}}
\]

**Ejemplo:** si el riesgo de negocio es \(a\) y \(D/E=2\):

\[
\text{riesgo financiero}=2a,\qquad
\text{riesgo total}=3a
\]

> Esta relación es el modelo simplificado de los materiales: supone deuda e intereses fijos y que el ROA recoge la variabilidad operativa. No incorpora cambios del coste de financiación, impuestos variables, quiebras ni otros factores.

---

## 7. Cómo resolver los ejercicios de la colección

### Ejercicios de ROA, ROE y financiación

1. Identifica \(EBIT\), intereses \(I\), deuda \(D\), patrimonio \(E\) y activos \(A\).
2. Calcula \(ROA=EBIT/A\).
3. Calcula \(EBT=EBIT-I\).
4. Calcula \(ROE=EBT/E\).
5. Comprueba con la expresión de apalancamiento:
   \[
   ROE=ROA+(D/E)(ROA-i), \quad i=I/D
   \]
6. Interpreta el signo de \(ROA-i\).

Para comparar años —como Endesa, DOGI, pymes o Gas Natural— no basta decir que la deuda subió o bajó. Conviene explicar por separado el cambio en EBIT, intereses, patrimonio y \(D/E\). En Gas Natural, el enunciado excluye los resultados extraordinarios del análisis solicitado: se debe mantener esa convención.

### Ejercicios de DOL, DFL y DTL

1. Calcula el margen de contribución: ventas menos costes variables.
2. Calcula EBIT: margen de contribución menos costes fijos.
3. Calcula EBT: EBIT menos intereses.
4. Aplica:
   \[
   DOL=\frac{MC}{EBIT},\quad DFL=\frac{EBIT}{EBT},\quad DTL=DOL\cdot DFL
   \]
5. Interpreta cada ratio con la pareja de resultados correspondiente.

### Ejercicios con escenarios y probabilidades

Para cada escenario:

1. Calcula ROA.
2. Calcula ROE con \(ROE=ROA+(D/E)(ROA-i)\), si corresponde.
3. Calcula el valor esperado ponderando cada resultado por su probabilidad.
4. Calcula la desviación media absoluta ponderada respecto de la media:
   \[
   \sum p_k|R_k-E(R)|
   \]

En el ejercicio Epsilon, los cinco escenarios tienen probabilidad 0,2, y se comparan tres niveles de endeudamiento: \(D/E=0,\ 1,\ 4\). La mecánica es la misma en los tres casos; al aumentar \(D/E\), se amplifica tanto la rentabilidad esperada cuando \(E(ROA)>i\) como la dispersión del ROE.

---

## 8. Lectura del examen tipo

Las preguntas conceptuales del examen comprueban estas distinciones:

- El apalancamiento operativo procede de los **costes fijos operativos**; el financiero, de los **intereses**.
- Si \(DFL=4\) y EBIT crece un 25 %, EBT cambia aproximadamente un \(4\times25\%=100\%\).
- \(D/E=1\) significa que deuda y patrimonio son iguales; por sí solo no dice si el apalancamiento es positivo.
- Con riesgo de negocio \(a\) y \(D/E=2\), el riesgo financiero es \(2a\) y el riesgo total \(3a\).
- El uso de deuda puede aumentar el riesgo financiero, pero no eleva siempre el ROE.

Para el caso CAFE del examen:

- **DOL 2018:** margen de contribución \(=14.000-10.500=3.500\); EBIT \(=1.300\).  
  \(DOL=3.500/1.300\approx2{,}69\).
- **ROA:** 2018 \(=1.300/8.320\approx15{,}6\%\); 2019 \(=1.900/8.640\approx22{,}0\%\).
- **Ventas de equilibrio de EBT 2019:** para EBT cero, EBIT debe cubrir intereses de 250. El margen de contribución porcentual es \((15.500-11.300)/15.500\approx27{,}10\%\).  
  \[
  S_{EBT=0}=\frac{F+I}{m}
  =\frac{2.300+250}{0{,}2710}\approx9.410
  \]
  La opción aproximada es **9.444 millones**, según el redondeo del examen.
- **DFL 2018:** \(1.300/1.100\approx1{,}18\), mide la variación porcentual de EBT respecto de EBIT.

---

## 9. Resumen de fórmulas

| Concepto | Fórmula |
|---|---|
| Activos | \(A=D+E\) |
| ROA | \(EBIT/A\) |
| EBT | \(EBIT-I\) |
| Coste de deuda | \(i=I/D\) |
| ROE antes de impuestos | \(EBT/E\) |
| Apalancamiento financiero | \(ROE=ROA+(D/E)(ROA-i)\) |
| Conversión de deuda sobre financiación total | \(D/E=q/(1-q)\), con \(q=D/(D+E)\) |
| Punto muerto en unidades | \(Q_0=F/(p-v)\) |
| Punto muerto operativo en ventas | \(S_0=F/m\) |
| Ventas para EBT cero | \(S=(F+I)/m\) |
| DOL | \(MC/EBIT\) |
| DFL | \(EBIT/EBT\) |
| DTL | \(DOL\times DFL=MC/EBT\) |
| ROE esperado | \(E(ROA)+(D/E)[E(ROA)-i]\) |
| Desviación media absoluta de ROE | \((1+D/E)\sigma_{ROA}\) |

### Errores frecuentes

1. Confundir \(D/E\) con \(D/(D+E)\).
2. Usar beneficio neto cuando el ejercicio pide ROE **antes de impuestos**.
3. Restar deuda en lugar de intereses al calcular EBT.
4. Afirmar que más deuda siempre aumenta el ROE: depende de \(ROA-i\).
5. Confundir DOL, DFL y DTL o describir mal qué dos magnitudes relacionan.
6. Calcular el punto muerto de EBIT cuando el enunciado pide EBT igual a cero; para EBT cero hay que cubrir también los intereses.
7. Llamar desviación típica a la desviación media absoluta usada en estos materiales.
8. Interpretar un DOL o DFL alto como “más rentabilidad” sin mencionar la amplificación del riesgo y la proximidad al punto muerto.