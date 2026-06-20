# Resolvedor de Balance de Masa — Separador de Dos Corrientes

Herramienta en Python para resolver balances de masa en un separador con una corriente de entrada y dos corrientes de salida, usando álgebra lineal.

## ¿Qué hace?

- Solicita al usuario los datos del proceso (flujo y composiciones)
- Plantea y resuelve el sistema de ecuaciones del balance de masa automáticamente
- Verifica la solución
- Exporta los resultados a un archivo CSV
- Genera gráficas de composición por corriente

## Ejemplo de uso

```
Ingrese flujo de entrada en kg: 100
Ingrese fraccion A del flujo de entrada: 0.4
Ingrese fraccion de A en el flujo de salida 1: 0.8
Ingrese fraccion de A en el flujo de salida 2: 0.1

Solución:
F1 = 42.86 kg/h
F2 = 57.14 kg/h

Resultados exportados a balance_masa.csv
```

## Fundamento matemático

El balance de masa genera el siguiente sistema de ecuaciones lineales:

```
F1 + F2 = F_total
xA1·F1 + xA2·F2 = xA_entrada · F_total
```

Resuelto con `numpy.linalg.solve`.

## Requisitos

```
numpy
pandas
matplotlib
```

Instalación:

```bash
pip install numpy pandas matplotlib
```

## Estructura del proyecto

```
resolvedor-balance-masa/
│
├── balance_masa.py       # Script principal
├── balance_masa.csv      # Resultados exportados (generado al correr)
└── README.md
```

## Autor

Justin Cruz — Estudiante de Ingeniería Química  
Universidad Técnica de Machala (UTMACHALA)  
GitHub: github.com/jcruz2529
