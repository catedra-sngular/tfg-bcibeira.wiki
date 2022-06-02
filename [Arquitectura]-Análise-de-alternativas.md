# Red Panda vs Kafka
Nunha primeira fase de análise semellaba que necesitabamos un sistema de mensaxería para comunicar o o servicor cos clientes que usaran a aplicación. Esto fixo pensar que o mellor era o uso de un Kafka, pero o descubremento de Red Panda fixo plantexar o seu uso en vez de Kafka.  
  
Diego Villodas, compañeiro de traballo, fixera unha comparativa destas dúas ferramentas e foi quen me axudou a descubrir estas dúas ferramentas. Tras ter unha charla con Diego, onde me explicou en que consiste a ferramenta de Red Panda e o motivo que o levou a investigar sobre o seu uso e vantaxes, cheguei á conclusión de que nos podía ser de gran utilidade para o meu proxecto. A continuación contarei un poco en que consiste Red Panda e porque usalo en vez de Kafka.  

### Antes de nada, ¿Qué é Red Panda?

Ao igual que Kafka, cando falamos de Red Panda falamos de unha plataforma de streaming distribuida. Habitualmente úsase en arquitecturas de datos de streaming en tempo real. Kafka proporciona unha plataforma unificada de alto rendemento e baixa latencia para o manexo dos datos en tempo real. Red Panda ademáis ten a vantaxe de que é compatible con Kafka pero non ao contrario.  

### ¿Baixa latencia?  
Cando tratatamos con unha gran ocupación das colas de traballo, realmente a latencia de Kafka non é o suficientemente baixa como nos gustaría aos desenvolvedores. É por iso que nace Red Panda. Red Panda optimiza a comunicación e á vez mellora a arquitectura facendoa máis simple, máis segura e con maior rendemento.  
  
<div>
  Comparativa de rendemento de Kafka e Red Panda:
<center><img src="https://github.com/catedra-corunet/tfg-bcibeira/blob/main/grafico.svg" alt="gráfica de rendemento" width="80%"></center>
  
Tras analizar un pouco a gráfica, podemos ver que o mencionado previamente era certo. Mentres que a latencia de Red Panda tende a ser baixa con calquera nivel de ocupación dos nodos, Kafka a partir de ter unha ocupación un pouco superior ao 50% comeza a elevar a latencia moi rapidamente.

## Características 

A nivel de arquitectura atopamos unha gran diferencia principal entra Red Panda e Kafka. Trátase da eliminación do nodo pai, chamado Zookeper, que é o que recibe e envía todos os mensaxes. Cando este recibe os mensaxes, delega nos seus nodos fillo que serán os encargados de realizar os cálculos necesarios e obter o resultado buscado. Esto fai que o Zookeper se poida saturar máis facilmente, xa que é o nodo que recibe e envía todos os mensaxes, e a caída deste nodo provocaría a caída total.  

En Red Panda sen embargo, todos os nodos están comunicados entre si, asumindo un deles o rol de líder nun primeiro momento, que asumiría un papel similar ao do Zookeper, pero que este irá rotando entre todos os nodos. Con este cambio liberarase a saturación do nodo principal e en caso de caída de un nodo, poderán seguir traballando os demais.  

<img src="https://github.com/catedra-corunet/tfg-bcibeira/blob/main/kafka.png" alt="arquitectura Kafka" width="50%">
<img src="https://github.com/catedra-corunet/tfg-bcibeira/blob/main/redpanda.png" alt="arquitectura Red Panda" width="49%">

### Vantaxes respecto a Kafka
- Un único binario para implementación e xestión.
- Non necesita un entorno con JVM.
- Optimización automática do hardware.
- Soporte nativo para Prometheus.
- Sen pérdida de datos por defecto mellorada (Kafka reduce o rendemento).
- Compatibilidade con proxy HTTP mellorada (Kafka require un binario extra).
- Compatibilidade con schemas registry mellorada (Kafka require un binario extra).
- WIP: Transformacións de datos basadas en Wasm.
- Outras xa mencionadas:
  - Transacións de Kafka 6 veces máis rápidas.
  - Latencia baixa con carga alta.
  - Reparto automático de datos e carga de traballo.
  - Operacións sen Zookeper.
  - Compatibilidade ca API de Kafka e os seus conectores.

# ¿Publicador-suscritor ou colas de mensaxes?  
Tras unha primeira fase de análise emerxeu a posibilidade de usar un patrón de mensaxería basado en colas de mensaxes en vez de un patrón publicador-suscritor, que é o patrón de mensaxería analizado na primeira fase de análise. Motivado por este cambio, analizarase nesta segunda fase o uso de RabitMQ en vez de Red Panda. 

### ¿Por qué usar RabbitMQ?
- Transmisión de mensaxes individual e directa: Pódense transmitir os mensaxes de forma directa a unha única cola, pertencente a un único consumidor. Esto é interesante xa que para a aplicación necesitamos que se comuniquen os clientes co servidor e os mensaxes non poderían ser vistos por outros clientes.
- Garantir a receptión das mensaxes: Permite que o consumidor acepte a entrega da mensaxe confirmando que o procesou adecuadamente ou en caso contrario, volver a procesalo.
- Gran rendemento: Aínda que non permite millóns de mensaxes como Red Panda, permites miles de mensaxes que é unha cantidade máis que suficiente para o uso que requerimos.
- Incorpora autenticación e control de acceso para cada compoñente.


### RabbitMQ 


### Referencias
[Kafka](https://apiumacademy.com/es/blog/casos-de-uso-y-beneficios-de-kafka/)  
[Características Red Panda](https://redpanda.com/blog/fast-and-safe/)  
[Vantaxes Red Panda](https://redpanda.com/platform/)  

