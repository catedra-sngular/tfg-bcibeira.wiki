# Análise de alternativas de software CFD  

## ¿Que é o CFD?  
É unha disciplina computacional que, partindo da mecánica de fluídos, utiliza estruturas de datos e cálculos numéricos para analizar e resolver problemas de dinámica de fluídos. As iniciais corresponden a _Computational Fluid Dynamics._

## ¿Cómo funciona o análise CFD?
En xeral, implica 3 fases:  
- Preprocesamento: Transfórmase o problema nun modelo computacional discreto e ideal. Tamén se crea unha malla para discretizar o dominio fluído, e aplícanse condicións de contorno nas superficies que o delimitan.
- Resolución: Realízanse cálculos numéricos sobre os problemas definidos no preprocesamento, a través de potentes solucionadores ou ferramentas. Estas brindan solucións precisas e rápidas.
- Postprocesamento: Unha vez obtido o resultado, estes visualízanse sobre a discretización do dominio para as diferentes magnitudes calculadas, e analízanse na fase final para obter os resultados que se buscaban como forzas aerodinámicas, campos de velocidades...

Beneficios.  
- Eficacia: O análise e resolución de ecuacións complexas non sería factible de xeito manual ou analítico.
- Maior flexibilidade: Pódense medir magnitudes limitadas a través de medios manuais, sen embargo, co uso destas ferramentas pódense medir simultaneamente todas as magnitudes físicas que se desexe.
- Resultados prácticos: Gracias ao análise CFD os enxeñeiros poden facer probas precisas antes de construír un deseño, co que poderán facer modificacións para mellorar a eficiencia do deseño.
- Simulación da realidade: A simulación permite cubrir un amplo espectro de fenómenos e condicións do mundo real, polo que pode xerar condicións ambientais e probar os deseños en diferentes condicións comprendendo o seu comportamento e rendemento.

## Fluxo de traballo habitual.  

Previamente ao uso da ferramenta de software para o análise CFD, imos ter que:

  - 1º. Definir os obxectivos do modelamento. Debemos ter claro que resultado estamos buscando, que magnitudes físicas nos interesan e como as imos utilizar. Tamén debemos pensar nas opcións que temos para o modelamento e as posibles opcións de simplificacións para saber as que imos utilizar. Por ultimo definir a grado de precisión necesario e o tempo que estamos dispostos a esperar polos resultados.  

  - 2º. Identificar o dominio a modelar. Aclarar o comezo e fin do dominio computacional. Tamén se pode definir nesta etapa se hai a posibilidade de aproximar ou simplificar o dominio a unha forma bidimensional ou simétrica.

Unha vez definidos os puntos anteriores, e co apoio dunha ferramenta software, debemos pasar polas seguintes etapas:

  - 3º. Creación do dominio computacional. Teremos que representar de forma gráfica o dominio a analizar. Unha vez representado trataremos de simplificar o máximo posible a forma eliminando partes que non afecten ao resultado pero si poida dificultar o proceso de malla.

  - 4º. Deseño e xeración da malla. Mediante o uso de elementos poliédricos ou prismáticos, deseñar unha malla para cubrir o volume total do dominio a analizar. Débese ter en conta que cantos máis puntos maior número de ecuacións a resolver, obtendo unha solución máis precisa pero, sen embargo, cun maior costo computacional e de tempo. Para optimizar o número de nodos, pódese facer un estudio de sensibilidade dos resultados á malla, obtendo a menor posible a partir de cal os resultados obtidos terán unha alta precisión e non variarán moito.

  - 5º. Configuración do modelo matemático. Definir as propiedades físicas dos materiais que interactúan, as ecuacións e tipos de aproximación a usar, e un amplo número de parámetros necesarios para aproximacións, sistemas de cálculo... Por último definir os sistema de parada da simulación, que pode ser por número máximo de iteracións ou por un valor máximo que se considere aceptable na diferencia do resultado calculado entre dúas iteracións consecutivas. 

  - 6º. Unha vez remate a ferramenta, toca examinar os resultados. A través de diversos gráficos xerados polas ferramentas de CFD e os visualizadores poderemos analizar como se van comportar certas magnitudes físicas no dominio seleccionado.

  - 7º. Finalmente revisar o modelo e configuración previa. Tendo en conta os resultados obtidos poderemos xulgar se algunha característica pode ser ignorada ou se identificou erroneamente, se o dominio era unha mostra significativa suficientemente grande, se a malla era adecuada. Rematado esta revisión poderemos volver atrás ao paso necesario e retomar o análise cambiando os valores ou parámetros necesarios.

### Inconvintes.
- Os produtos de maior calidade teñen un custo moi elevado.
- Existe un limitado espectro de software gratuíto que poida competir cas ferramentas de pago.
- Certa complexidade. Non sería estraño equivocarse na configuración.
- Para algunhas ferramentas é necesario unha máquina potente para o obter o cálculo nun tempo razoable.

### Vantaxes.
- Axiliza os cálculos.
- Representación gráfica.
- Resultados cunha boa aproximación á realidade.
- Aforro do custo e tempo nas probas en túnel de vento.

### Alternativas.
- Simulacións en túnel de vento en modelos reducidos

Para obter estas conclusións só se tiveron en conta ferramentas con interface gráfica xa que as demais eran complexas de comprender e usar. Tivéronse en conta as seguintes:  
  
Autodesk CFD, SimScale, Ansys, OpenFOAM**, CFD Module, Simcenter, Flowsquare**,
ParaView, Altair, SOLIDWORKS.  

**Ferramentas de código aberto

Referencias.  
https://geekflare.com/best-cfd-analysis-software/  
https://www.altair.com.es/hyperworks/  
https://www.youtube.com/watch?v=9cWxkn8sjLQ  
