### Tipo de base de datos
A base de datos escollida é unha base de datos documental, que é non relacional.  
Estas bases de datos, orientadas a almacenaxe de documentatos, gardan os datos nun conxunto de pares clave-valor chamado documento en formato JSON ou similar.  
Ao contrario que as bases de datos relacionais non teñen un esquema a seguir, aínda que se poden engadir, polo que aceptarán formatos moi diferentes de datos. Os documentos teñen unha clave identificadora a cal facilitará as operacións CRUD.  

### Motivación
Escolleuse unha base de datos documental debido a que os datos que interesan almacenar neste proxecto son maioritariamenmte os documentos de envíados e xerados os cales van estar nun formato JSON ou similar, os cales adoitarán ter moitos campos e dun ficheiro o normal sería que houbera grandes variacións dos campos a persistir.  

### MongoDB
MongoDB foi a elección para a xestión da base de datos. É un sistema de base de datos NoSQL orientado a documentos, de código aberto y escrito en C++, que en lugar de gardar os datos en taboas,faino en estructuras de datos BSON (similar a JSON) con un esquema dinámico.  
A súa principal característica é a velocidade, que consegue un balance perfecto entre rendemento y funcionalidade.