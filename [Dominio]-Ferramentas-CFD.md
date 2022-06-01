# Ferramentas de software CFD  

## ¿Que é un CFD?  
É unha parte da mecánica de fluidos que utiliza estructuras de datos e cálculos para analizar e resolver problemas de fluxo de fluidos.  

## ¿Cómo funciona o análise CFD?  
En xeral, conleva 3 fases:  
- Preprocesamento: Transfórmase o problema nun modelo computacional discreto e ideal. Tamén se crea unha malla e aplícanse condicións de entornos nas superficies que interactuan.
- Resolución: Realízanse cálculos reais sobre os problemas a través de potentes solucionadores ou ferramentas. Estas brindan solucións precisas e rápidas.
- Postprocesamento: Unha vez visualizado o resultado, estes analízanse na fase final para concluir os resultados en forma de táboas, gráficos, imaxes...

Beneficios.  
- Eficiencia: O analise e resolución de ecuacións complexas levaría moito tempo ou sería casi imposíbel trantando de resolvelo manualmente con probas e cálculos convencionais.
- Maior flexibilidade: Pódense medir magnitudes limitadas a través de medios manuais, sen embargo, co uso destas ferramentas pódense medir simultaneamente todas as magnitudes físicas que desee.
- Resultados prácticos: Gracias ao analise CFD os inxeñeiros poden facer probas precisas antes de contruir un deseño co que poderan facer modificacións para mellorar a eficiencia do diseño.
- Experiencia real: A simulación inclúe varios fenómenos e condicións do mundo real, polo que pode serar condicións ambientais e probar os deseños en diferentes condicións comprendendo o seu comportamento e rendemento.

## Fluxo de traballo habitual.  

Previamente ao uso da ferramenta de software para o analise CFD, imos ter que:

  - 1º. Definir os obxectivos do modelamento. Debemos ter claro que resultado estamos buscando e que magnitudes físicas nos interesan e como as imos utilizar. Tamén debemos pensar nas opcións que temos para o modelamento e as posibles opcións de simplificacións para saber as que imos utilizar. Por ultimo definir a grado de precisión necesario e o tempo que estamos dispostos a esperar polos resultados.  

  - 2º. Identificar o dominio a modelar. Aclarar o comezo e fin do dominio computacional. Tamén se pode definir nesta etapa se hai a posibilidade de aproximar ou simplificar o dominio a unha forma bidimensional ou simétrica.

Unha vez definidos os puntos anteriores, e co apoio dunha ferramenta software, debemos pasar polas seguintes etapas:

  - 3º. Creación do dominio computacional. Teremos que representar de forma gráfica o dominio a analizar. Unha vez representado trataremos de simplificar o máximo posible a forma eliminando partes que non afecten ao resultado pero si poida dificultar o proceso de malla.

  - 4º. Deseño e xeración da malla. Mediante o uso de poliedros ou prismas deseñar unha malla para recubrir o dominio a analizar. Débese ter en conta que cantos máis puntos maior número de ecuacións a resolver, obtendo unha solucion máis precisa pero, sen embargo, maior coste e tempo será necesario. PAra optimizar o número de puntos pódese facer un estudio que garantiza un número de puntos nos que a partir de ahí, os resultados obtidos terán unha alta precisión e non variarán moito.

  - 5º. Configuración do modelo matemático. Definir as propiedades físicas dos materiales que interactúan, as ecuacións e tipos de aproximación a usar, e un montón de parametros máis. Por último definir os sistema de parada, que pode ser por número máxima de iteracións ou por un número máximo de residuales xerados ca aproximación do sistema de ecuacións.

  - 6º. Unha vez remate a ferramenta, toca examinar os resultados. A través de diversos gráficos xerados pola ferramenta poderemos visualizar como se van comportar certas magnitudes fisicas no dominio seleccionado.

  - 7º. Finalmente revisar o modelo e configuración previa. Tendo en conta os resultados obtidos poderemos xulgar se algunha característica pode ser ignorada ou se identificou erroneamente, se o dominio era unha mostra significativa suficientemente grande, se a malla era adecuada. Rematado esta revisión poderemos volver atrás ao paso necesario e retomar o analise cambiando os valores ou parámetros necesarios.


### Inconvintes.
- Os productos de maior calidade teñen un custo moi elevado. Pouco software gratuito pode competir cas boas ferramentas de pago.
- Case non se atopan ferramentas gratuitas con un bo nivel de precisión.
- Certa complexidade. Non sería extraño equivocarse na configuración.
- Para algunhas ferramentas é necesario unha máquina potente para o obter o cálculo nun tempo razonable.

### Vantaxes.
- Axiliza os cálculos.
- Representación gráfica.
- Resultados bastante precisos.
- Aforro do custo e tempo nas probas empíricas

### Alternativas.
- ...


Para obter estas conclusións só se tiveron en conta ferramentas con interface gráfica xa que as demais eran complexas de comprender e usar. Tivéronse en conta as seguintes:  
  
Autodesk CFD, SimScale, Ansys, OpenFOAM**, CFD Module, Simcenter, Flowsquare**,
ParaView, Altair, SOLIDWORKS.  

**Ferramentas de código aberto

Referencias.  
https://geekflare.com/best-cfd-analysis-software/  
https://www.altair.com.es/hyperworks/  
https://www.youtube.com/watch?v=9cWxkn8sjLQ  
