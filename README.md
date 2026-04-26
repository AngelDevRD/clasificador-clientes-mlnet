# clasificador-clientes-mlnet

## Descripción
Aplicación de consola en C# que utiliza ML.NET para entrenar y evaluar un modelo de clasificación de clientes. Carga datos, entrena un modelo de machine learning y predice la clasificación de nuevos clientes.

## Funcionalidades
- Entrenamiento de modelo de clasificación con ML.NET AutoML
- Evaluación del rendimiento del modelo
- Predicción sobre nuevos datos de clientes
- Dos configuraciones de modelo (MLModel1, MLModel2)

## Tecnologías utilizadas
- **Lenguaje:** C# (.NET Framework)
- **Librería:** ML.NET (Microsoft.ML)
- **Tipo de modelo:** Clasificación binaria / multiclase

## Cómo ejecutar el proyecto

### Requisitos previos
- Visual Studio 2022
- .NET Framework 4.x
- NuGet: Microsoft.ML

### Ejecución
Abrir `ClienteClassifier.sln` en Visual Studio y ejecutar con F5.

## Estructura del proyecto
```
clasificador-clientes-mlnet/
├── Program.cs               # Punto de entrada
├── MLModel1.consumption.cs  # Código de consumo del modelo
├── MLModel1.evaluate.cs     # Evaluación del modelo
├── MLModel1.training.cs     # Entrenamiento del modelo
├── MLModel1.mbconfig        # Configuración del modelo AutoML
└── MLModel1.mlnet           # Modelo entrenado serializado
```

## Notas adicionales
- El archivo `.mlnet` contiene el modelo ya entrenado
- Posible mejora: exponer como API REST para predicciones en tiempo real
