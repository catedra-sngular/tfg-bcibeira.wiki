Tras ter unha charla con Diego Villodas, onde me explicou en que consiste a ferramenta de red panda e o motivo que o levou a investigar sobre o seu uso e vantaxes, cheguei á conclusión de que nos vai ser de gran utilidade para o noso novo proxecto. A continuación contarei un poco en que consiste Red Panda e porque usalo en vez de Kafka.  

### Antes de nada, ¿Qué é red panda?

Ao igual que Kafka, cando falamos de Red panda falamos de unha plataforma de streaming distribuida. Habitualmente úsase en arquitecturas de datos de streaming en tempo real. Kafka proporciona unha plataforma unificada de alto rendemento e baixa latencia para o manexo dos datos en tempo real. Red Panda ademáis ten a vantaxe de que é compatible con Kafka pero non ao contrario.  

### ¿Baixa latencia?  
Cando tratatamos con unha gran ocupación das colas de traballo, realmente a latencia de Kafka non é o suficientemente baixa como nos gustaría aos desenvolvedores. É por eso que nace Red Panda. Red Panda optimiza a comunicación e á vez mellora a arquitectura facendoa máis simple, máis segura e con maior rendemento.  
  
<div>
  Comparativa de rendemento de Kafka e Red Panda:
<center>
    <img src="https://github.com/catedra-corunet/tfg-bcibeira/blob/main/grafico.svg" alt="gráfica de rendemento" width="80%">
</center>
  
Tras analizar un pouco a gráfica, podemos ver que o mencionado previamente era certo. Mentres que a latencia de Red Panda tende a ser baixa con calquera nivel de ocupación dos nodos, Kafka a partir de ter unha ocupación un pouco superior ao 50% comeza a elevar a latencia moi rapidamente.

## Características 

A nivel de arquitectura atopamos unha gran diferencia principal entra Red Panda e Kafka. Trátase da eliminación de un nodo pai chamado Zookeper, que é o que recibe e envía todos os mensaxes.  

Cando este recibe os mensaxes, delega nos seus nodos fillo que serán os encargados de realizar os calculos necesarios e obter o resultado buscado. Esto fai que o Zookeper se poida saturar máis facilmente, xa que a caída deste nodo principal provocaría a caída total.  

En Red Panda sen embargo, os nodos están comunicados entre todos e habería un lider, que asumiría un papel similar ao do Zookeper, pero que este irá rotando entre todos os nodos. Con este liberarase a saturación do nodo principal e en caso de caída de un nodo, poderán seguir traballando os demais.  

<img src="https://github.com/catedra-corunet/tfg-bcibeira/blob/main/kafka.png" alt="arquitectura Kafka" width="50%">
<img src="https://github.com/catedra-corunet/tfg-bcibeira/blob/main/redpanda.png" alt="arquitectura Red Panda" width="49%">


## Referencias
[Vantaxes Red Panda](https://redpanda.com/blog/fast-and-safe/)  
[Kafka](https://apiumacademy.com/es/blog/casos-de-uso-y-beneficios-de-kafka/)  
