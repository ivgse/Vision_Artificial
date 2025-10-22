# Vision_Artificial

En este proyecto se usan redes neuronales para crear un modelo para calcular la edad de personas, mediante el entrenamiento con un conjunto de fotos de personas y también con un generador. El objetivo de que se utilice para autorizar la venta de alcohol solo a mayores de edad.

Este proyecto utiliza un conjunto con gran cantidad de imagenes, en una carpeta se encuentran los archivos con el nombre de la imagen y la edad de la persona, el cual será el target. En otra carpeta se encuentran las imagenes. Durante el preprocesamiento, se relacionan estos archivos para poder entrenar el modelo; También se generan gráficos para visualizar la distribución de las edades. Posteriormente se genera la función personalizada para convertir las imagenes en vectores, de esta manera podrán ser estudiadas por los modelos. Y se muestran agunos ejemplos de las imagenes con las que se trabajara.

Para el modelado, se crea una función para cargar los datasets de entrenamiento y test mediante Imagedatagenerator para crear más imagenes a partir de las caracteristicas que deseamos alterar para que el modelo aprenda de un conjunto más 'flexible'.

También se crea una función para crear el modelo a partir de redes neuronales, dentro de la función se define la arquitectura de la red y parametros como la función de activación, el optimizador y las funciones de perdida para evaluar el modelo.

Se crea una tercer función para entrenar el modelo y tener control sobre los hiperparametros utilizados al momento de probar y evaluar los resultados.

Para este caso en particular, tanto el modelo entrenado con ResNet, como el modelo con redes convolusionales dan un EAM alto que no es aceptable para aplicación como filtro en la venta de alcohol, aunque podría utilizarse como herramientas de venta cruzada o campañas personalizadas para cierto tipo de clientes.
