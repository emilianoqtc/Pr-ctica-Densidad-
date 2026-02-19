# Pr-ctica-Densidad-
```mermaid
flowchart TD

A[Inicio] --> B[Rotular 9 vasos de precipitado]

B --> C[Clasificar muestras]
C --> C1[Agua destilada - Caliente / Templada / Fría]
C --> C2[Agua de la llave - Caliente / Templada / Fría]
C --> C3[Agua con sal - Caliente / Templada / Fría]

C1 --> D[Llenar con 200 ml de agua destilada]
C2 --> E[Llenar con 200 ml de agua de la llave]
C3 --> F[Llenar con 200 ml de agua de la llave y agregar 2 g de sal]

D --> G[Ajustar temperatura]
E --> G
F --> G

G --> H{Tipo de muestra}

H -->|Caliente| I[Calentar en plancha hasta 60 C]
H -->|Fria| J[Banio de hielo hasta 4 C]
H -->|Templada| K[Temperatura ambiente]

I --> L[Toma de lecturas]
J --> L
K --> L

L --> M[Colocar 100 ml en probeta]
M --> N[Introducir densimetro sin tocar paredes]
N --> O[Esperar equilibrio]
O --> P[Leer densidad]
P --> Q[Registrar temperatura]
Q --> R[Regresar muestra al vaso]

R --> S{Faltan muestras?}
S -->|Si| L
S -->|No| T[Registrar datos en tabla]

T --> U[Fin]
```
