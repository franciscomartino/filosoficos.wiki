### Documentación del Modelado

En el siguiente notebook de Python modelaremos y procesaremos el dataset elegido para la generación del Trabajo Final.

Somos el grupo "Filosóficos" cuyos integrantes son:
- Dayana Ortega (d.ortegal@uniandes.edu.co)
- Francisco Martino (f.martino@uniandes.edu.co)
- David Romero (da.romeroa@uniandes.edu.co)
- Edgar García (es.garciam1@uniandes.edu.co)

[Página web](https://datastudio.google.com/reporting/6e3f0b24-5e0d-4b4b-a112-2ced1939ffbd)

```python
# Primero importamos las librerías necesarias de Python que nos ayudarán al modelado

import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt

# Procedemos a leer el dataset que corresponde a los resultados del examen Saber 11 (Icfes). Hemos tomado dos cohortes: 20201 y 20211

datos1 = pd.read_csv('SB11_20211.txt', sep="¬")
datos1 = pd.DataFrame(datos1)

datos2 = pd.read_csv('SB11_20201.txt', sep="¬")
datos2 = pd.DataFrame(datos2)

datos= pd.concat([datos1, datos2], axis=0)

##datos.head()
##datos.describe().T
```

    <ipython-input-1-e1340173b7d7>:8: ParserWarning: Falling back to the 'python' engine because the separator encoded in utf-8 is > 1 char long, and the 'c' engine does not support such separators; you can avoid this warning by specifying engine='python'.
      datos1 = pd.read_csv('SB11_20211.txt', sep="¬")
    <ipython-input-1-e1340173b7d7>:11: ParserWarning: Falling back to the 'python' engine because the separator encoded in utf-8 is > 1 char long, and the 'c' engine does not support such separators; you can avoid this warning by specifying engine='python'.
      datos2 = pd.read_csv('SB11_20201.txt', sep="¬")
    


```python
# Vemos cuántas filas y columnas tiene el dataset

print("\nDIMENSIONES \n")
print("Dimensiones: ", datos.shape[0], " filas y ", datos.shape[1], "columnas")

```

    
    DIMENSIONES 
    
    Dimensiones:  30963  filas y  82 columnas
    


```python
# Describnos las columnas del Dataset
print("\nCOLUMNAS \n")
print(datos.info())
```

    
    COLUMNAS 
    
    <class 'pandas.core.frame.DataFrame'>
    Int64Index: 30963 entries, 0 to 15434
    Data columns (total 82 columns):
     #   Column                         Non-Null Count  Dtype  
    ---  ------                         --------------  -----  
     0   ESTU_TIPODOCUMENTO             30963 non-null  object 
     1   ESTU_NACIONALIDAD              30963 non-null  object 
     2   ESTU_GENERO                    30957 non-null  object 
     3   ESTU_FECHANACIMIENTO           30963 non-null  object 
     4   PERIODO                        30963 non-null  int64  
     5   ESTU_CONSECUTIVO               30963 non-null  object 
     6   ESTU_ESTUDIANTE                30963 non-null  object 
     7   ESTU_PAIS_RESIDE               30963 non-null  object 
     8   ESTU_TIENEETNIA                28508 non-null  object 
     9   ESTU_DEPTO_RESIDE              30191 non-null  object 
     10  ESTU_COD_RESIDE_DEPTO          30191 non-null  float64
     11  ESTU_MCPIO_RESIDE              30191 non-null  object 
     12  ESTU_COD_RESIDE_MCPIO          30191 non-null  float64
     13  FAMI_ESTRATOVIVIENDA           28649 non-null  object 
     14  FAMI_PERSONASHOGAR             29019 non-null  object 
     15  FAMI_CUARTOSHOGAR              28971 non-null  object 
     16  FAMI_EDUCACIONPADRE            28730 non-null  object 
     17  FAMI_EDUCACIONMADRE            28723 non-null  object 
     18  FAMI_TRABAJOLABORPADRE         28948 non-null  object 
     19  FAMI_TRABAJOLABORMADRE         28948 non-null  object 
     20  FAMI_TIENEINTERNET             28754 non-null  object 
     21  FAMI_TIENECOMPUTADOR           29015 non-null  object 
     22  FAMI_TIENELAVADORA             28996 non-null  object 
     23  FAMI_TIENEHORNOMICROOGAS       28984 non-null  object 
     24  FAMI_TIENESERVICIOTV           28725 non-null  object 
     25  FAMI_TIENEAUTOMOVIL            28958 non-null  object 
     26  FAMI_TIENEMOTOCICLETA          28963 non-null  object 
     27  FAMI_TIENECONSOLAVIDEOJUEGOS   28963 non-null  object 
     28  FAMI_NUMLIBROS                 28283 non-null  object 
     29  FAMI_COMELECHEDERIVADOS        28539 non-null  object 
     30  FAMI_COMECARNEPESCADOHUEVO     28729 non-null  object 
     31  FAMI_COMECEREALFRUTOSLEGUMBRE  28699 non-null  object 
     32  FAMI_SITUACIONECONOMICA        28941 non-null  object 
     33  ESTU_DEDICACIONLECTURADIARIA   28733 non-null  object 
     34  ESTU_DEDICACIONINTERNET        28694 non-null  object 
     35  ESTU_HORASSEMANATRABAJA        28995 non-null  object 
     36  ESTU_TIPOREMUNERACION          28918 non-null  object 
     37  COLE_CODIGO_ICFES              30963 non-null  int64  
     38  COLE_COD_DANE_ESTABLECIMIENTO  30963 non-null  int64  
     39  COLE_NOMBRE_ESTABLECIMIENTO    30963 non-null  object 
     40  COLE_GENERO                    30963 non-null  object 
     41  COLE_NATURALEZA                30963 non-null  object 
     42  COLE_CALENDARIO                30963 non-null  object 
     43  COLE_BILINGUE                  25793 non-null  object 
     44  COLE_CARACTER                  29296 non-null  object 
     45  COLE_COD_DANE_SEDE             30963 non-null  int64  
     46  COLE_NOMBRE_SEDE               30963 non-null  object 
     47  COLE_SEDE_PRINCIPAL            30963 non-null  object 
     48  COLE_AREA_UBICACION            30963 non-null  object 
     49  COLE_JORNADA                   30963 non-null  object 
     50  COLE_COD_MCPIO_UBICACION       30963 non-null  int64  
     51  COLE_MCPIO_UBICACION           30963 non-null  object 
     52  COLE_COD_DEPTO_UBICACION       30963 non-null  int64  
     53  COLE_DEPTO_UBICACION           30963 non-null  object 
     54  ESTU_PRIVADO_LIBERTAD          30963 non-null  object 
     55  ESTU_COD_MCPIO_PRESENTACION    30963 non-null  int64  
     56  ESTU_MCPIO_PRESENTACION        30963 non-null  object 
     57  ESTU_DEPTO_PRESENTACION        30963 non-null  object 
     58  ESTU_COD_DEPTO_PRESENTACION    30963 non-null  int64  
     59  PUNT_LECTURA_CRITICA           30963 non-null  int64  
     60  PERCENTIL_LECTURA_CRITICA      30963 non-null  int64  
     61  DESEMP_LECTURA_CRITICA         30963 non-null  int64  
     62  PUNT_MATEMATICAS               30963 non-null  int64  
     63  PERCENTIL_MATEMATICAS          30963 non-null  int64  
     64  DESEMP_MATEMATICAS             30963 non-null  int64  
     65  PUNT_C_NATURALES               30963 non-null  int64  
     66  PERCENTIL_C_NATURALES          30963 non-null  int64  
     67  DESEMP_C_NATURALES             30963 non-null  int64  
     68  PUNT_SOCIALES_CIUDADANAS       30963 non-null  int64  
     69  PERCENTIL_SOCIALES_CIUDADANAS  30963 non-null  int64  
     70  DESEMP_SOCIALES_CIUDADANAS     30963 non-null  int64  
     71  PUNT_INGLES                    30880 non-null  float64
     72  PERCENTIL_INGLES               30916 non-null  float64
     73  DESEMP_INGLES                  30916 non-null  object 
     74  PUNT_GLOBAL                    30963 non-null  int64  
     75  PERCENTIL_ESPECIAL_GLOBAL      155 non-null    float64
     76  PERCENTIL_GLOBAL               30880 non-null  float64
     77  ESTU_ESTADOINVESTIGACION       30963 non-null  object 
     78  ESTU_INSE_INDIVIDUAL           14744 non-null  float64
     79  ESTU_NSE_INDIVIDUAL            14744 non-null  float64
     80  ESTU_NSE_ESTABLECIMIENTO       15430 non-null  float64
     81  ESTU_GENERACION-E              15435 non-null  object 
    dtypes: float64(9), int64(21), object(52)
    memory usage: 19.6+ MB
    None
    


```python
# Procedemos a borrar los Datos faltantes

#Primero vemos qué columnas tienen datos faltantes
print("\nDATOS FALTANTES \n")
null_columns = datos.columns[datos.isnull().any()]
print(null_columns)
```

    
    DATOS FALTANTES 
    
    Index(['ESTU_GENERO', 'ESTU_TIENEETNIA', 'ESTU_DEPTO_RESIDE',
           'ESTU_COD_RESIDE_DEPTO', 'ESTU_MCPIO_RESIDE', 'ESTU_COD_RESIDE_MCPIO',
           'FAMI_ESTRATOVIVIENDA', 'FAMI_PERSONASHOGAR', 'FAMI_CUARTOSHOGAR',
           'FAMI_EDUCACIONPADRE', 'FAMI_EDUCACIONMADRE', 'FAMI_TRABAJOLABORPADRE',
           'FAMI_TRABAJOLABORMADRE', 'FAMI_TIENEINTERNET', 'FAMI_TIENECOMPUTADOR',
           'FAMI_TIENELAVADORA', 'FAMI_TIENEHORNOMICROOGAS',
           'FAMI_TIENESERVICIOTV', 'FAMI_TIENEAUTOMOVIL', 'FAMI_TIENEMOTOCICLETA',
           'FAMI_TIENECONSOLAVIDEOJUEGOS', 'FAMI_NUMLIBROS',
           'FAMI_COMELECHEDERIVADOS', 'FAMI_COMECARNEPESCADOHUEVO',
           'FAMI_COMECEREALFRUTOSLEGUMBRE', 'FAMI_SITUACIONECONOMICA',
           'ESTU_DEDICACIONLECTURADIARIA', 'ESTU_DEDICACIONINTERNET',
           'ESTU_HORASSEMANATRABAJA', 'ESTU_TIPOREMUNERACION', 'COLE_BILINGUE',
           'COLE_CARACTER', 'PUNT_INGLES', 'PERCENTIL_INGLES', 'DESEMP_INGLES',
           'PERCENTIL_ESPECIAL_GLOBAL', 'PERCENTIL_GLOBAL', 'ESTU_INSE_INDIVIDUAL',
           'ESTU_NSE_INDIVIDUAL', 'ESTU_NSE_ESTABLECIMIENTO', 'ESTU_GENERACION-E'],
          dtype='object')
    


```python
# Luego vemos la cantidad de datos faltantes por columna

print("\nCantidad de datos faltantes por columna\n")
print(datos[null_columns].isnull().sum().sort_values(ascending=False))
```

    
    Cantidad de datos faltantes por columna
    
    PERCENTIL_ESPECIAL_GLOBAL        30808
    ESTU_NSE_INDIVIDUAL              16219
    ESTU_INSE_INDIVIDUAL             16219
    ESTU_NSE_ESTABLECIMIENTO         15533
    ESTU_GENERACION-E                15528
    COLE_BILINGUE                     5170
    FAMI_NUMLIBROS                    2680
    ESTU_TIENEETNIA                   2455
    FAMI_COMELECHEDERIVADOS           2424
    FAMI_ESTRATOVIVIENDA              2314
    ESTU_DEDICACIONINTERNET           2269
    FAMI_COMECEREALFRUTOSLEGUMBRE     2264
    FAMI_EDUCACIONMADRE               2240
    FAMI_TIENESERVICIOTV              2238
    FAMI_COMECARNEPESCADOHUEVO        2234
    FAMI_EDUCACIONPADRE               2233
    ESTU_DEDICACIONLECTURADIARIA      2230
    FAMI_TIENEINTERNET                2209
    ESTU_TIPOREMUNERACION             2045
    FAMI_SITUACIONECONOMICA           2022
    FAMI_TRABAJOLABORMADRE            2015
    FAMI_TRABAJOLABORPADRE            2015
    FAMI_TIENEAUTOMOVIL               2005
    FAMI_TIENECONSOLAVIDEOJUEGOS      2000
    FAMI_TIENEMOTOCICLETA             2000
    FAMI_CUARTOSHOGAR                 1992
    FAMI_TIENEHORNOMICROOGAS          1979
    ESTU_HORASSEMANATRABAJA           1968
    FAMI_TIENELAVADORA                1967
    FAMI_TIENECOMPUTADOR              1948
    FAMI_PERSONASHOGAR                1944
    COLE_CARACTER                     1667
    ESTU_MCPIO_RESIDE                  772
    ESTU_DEPTO_RESIDE                  772
    ESTU_COD_RESIDE_DEPTO              772
    ESTU_COD_RESIDE_MCPIO              772
    PUNT_INGLES                         83
    PERCENTIL_GLOBAL                    83
    DESEMP_INGLES                       47
    PERCENTIL_INGLES                    47
    ESTU_GENERO                          6
    dtype: int64
    


```python

# Seleccionamos las columnas a considerar en el estudio, a partir de las hipótesis previas que tenemos para poder contar la historia
# de la relación de los resultados del examen por distintas variables socio - demográficas

cols = ["ESTU_GENERO","ESTU_FECHANACIMIENTO","PERIODO","ESTU_CONSECUTIVO","ESTU_DEPTO_RESIDE",
        "ESTU_MCPIO_RESIDE","FAMI_ESTRATOVIVIENDA","FAMI_PERSONASHOGAR","FAMI_CUARTOSHOGAR","FAMI_EDUCACIONPADRE",
        "FAMI_EDUCACIONMADRE","FAMI_TRABAJOLABORPADRE","FAMI_TRABAJOLABORMADRE","FAMI_TIENEINTERNET","FAMI_TIENECOMPUTADOR",
        "FAMI_TIENELAVADORA","FAMI_TIENEHORNOMICROOGAS","FAMI_TIENESERVICIOTV","FAMI_TIENEAUTOMOVIL","FAMI_TIENEMOTOCICLETA",
        "FAMI_TIENECONSOLAVIDEOJUEGOS","FAMI_NUMLIBROS","FAMI_COMELECHEDERIVADOS","FAMI_COMECARNEPESCADOHUEVO",
        "FAMI_COMECEREALFRUTOSLEGUMBRE","FAMI_SITUACIONECONOMICA","ESTU_DEDICACIONLECTURADIARIA","ESTU_DEDICACIONINTERNET",
        "ESTU_HORASSEMANATRABAJA","ESTU_TIPOREMUNERACION","COLE_GENERO","COLE_BILINGUE","COLE_CARACTER","COLE_AREA_UBICACION",
        "COLE_JORNADA","PUNT_LECTURA_CRITICA","PUNT_MATEMATICAS","PUNT_C_NATURALES","PUNT_SOCIALES_CIUDADANAS","PUNT_INGLES",
        "PUNT_GLOBAL"]


# Limpieza de los datos faltantes
df_clean = datos[cols].dropna()
print("\nDimensiones df_cleaned: ", df_clean.shape[0], " filas y ", df_clean.shape[1], "columnas")
#print(df_clean.head())
print("\nCOLUMNAS NUEVAS\n")
print(df_clean.info())

print("\nDatos eliminados del estudio: ", 1- (df_clean.shape[0]/datos.shape[0]))
```

    
    Dimensiones df_cleaned:  21998  filas y  41 columnas
    
    COLUMNAS NUEVAS
    
    <class 'pandas.core.frame.DataFrame'>
    Int64Index: 21998 entries, 0 to 15434
    Data columns (total 41 columns):
     #   Column                         Non-Null Count  Dtype  
    ---  ------                         --------------  -----  
     0   ESTU_GENERO                    21998 non-null  object 
     1   ESTU_FECHANACIMIENTO           21998 non-null  object 
     2   PERIODO                        21998 non-null  int64  
     3   ESTU_CONSECUTIVO               21998 non-null  object 
     4   ESTU_DEPTO_RESIDE              21998 non-null  object 
     5   ESTU_MCPIO_RESIDE              21998 non-null  object 
     6   FAMI_ESTRATOVIVIENDA           21998 non-null  object 
     7   FAMI_PERSONASHOGAR             21998 non-null  object 
     8   FAMI_CUARTOSHOGAR              21998 non-null  object 
     9   FAMI_EDUCACIONPADRE            21998 non-null  object 
     10  FAMI_EDUCACIONMADRE            21998 non-null  object 
     11  FAMI_TRABAJOLABORPADRE         21998 non-null  object 
     12  FAMI_TRABAJOLABORMADRE         21998 non-null  object 
     13  FAMI_TIENEINTERNET             21998 non-null  object 
     14  FAMI_TIENECOMPUTADOR           21998 non-null  object 
     15  FAMI_TIENELAVADORA             21998 non-null  object 
     16  FAMI_TIENEHORNOMICROOGAS       21998 non-null  object 
     17  FAMI_TIENESERVICIOTV           21998 non-null  object 
     18  FAMI_TIENEAUTOMOVIL            21998 non-null  object 
     19  FAMI_TIENEMOTOCICLETA          21998 non-null  object 
     20  FAMI_TIENECONSOLAVIDEOJUEGOS   21998 non-null  object 
     21  FAMI_NUMLIBROS                 21998 non-null  object 
     22  FAMI_COMELECHEDERIVADOS        21998 non-null  object 
     23  FAMI_COMECARNEPESCADOHUEVO     21998 non-null  object 
     24  FAMI_COMECEREALFRUTOSLEGUMBRE  21998 non-null  object 
     25  FAMI_SITUACIONECONOMICA        21998 non-null  object 
     26  ESTU_DEDICACIONLECTURADIARIA   21998 non-null  object 
     27  ESTU_DEDICACIONINTERNET        21998 non-null  object 
     28  ESTU_HORASSEMANATRABAJA        21998 non-null  object 
     29  ESTU_TIPOREMUNERACION          21998 non-null  object 
     30  COLE_GENERO                    21998 non-null  object 
     31  COLE_BILINGUE                  21998 non-null  object 
     32  COLE_CARACTER                  21998 non-null  object 
     33  COLE_AREA_UBICACION            21998 non-null  object 
     34  COLE_JORNADA                   21998 non-null  object 
     35  PUNT_LECTURA_CRITICA           21998 non-null  int64  
     36  PUNT_MATEMATICAS               21998 non-null  int64  
     37  PUNT_C_NATURALES               21998 non-null  int64  
     38  PUNT_SOCIALES_CIUDADANAS       21998 non-null  int64  
     39  PUNT_INGLES                    21998 non-null  float64
     40  PUNT_GLOBAL                    21998 non-null  int64  
    dtypes: float64(1), int64(6), object(34)
    memory usage: 7.0+ MB
    None
    
    Datos eliminados del estudio:  0.28953912734554144
    


```python
#Analisis Region
#Se crea variable region a partir del departamento para analisis
region_andina = ['ANTIOQUIA','BOGOTÁ','BOYACA','CALDAS','CUNDINAMARCA','HUILA','NORTE SANTANDER','QUINDIO','RISARALDA','SANTANDER','TOLIMA']
region_caribe = ['CESAR','ATLANTICO','MAGDALENA','BOLIVAR','SUCRE','SAN ANDRES','LA GUAJIRA','CORDOBA']
region_amazonica = ['AMAZONAS','CAQUETA','GUAINIA','GUAVIARE','PUTUMAYO','VAUPES']
region_pacifica = ['VALLE','CAUCA','NARIÑO','CHOCO']
region_orinoquia = ['ARAUCA','META','CASANARE','VICHADA']

def clasifica_region(row):
    if row['ESTU_DEPTO_RESIDE'] in region_caribe:
        return 'REGION CARIBE'
    elif row['ESTU_DEPTO_RESIDE'] in region_andina:
        return 'REGION ANDINA'
    elif row['ESTU_DEPTO_RESIDE'] in region_amazonica:
        return 'REGION AMAZONICA'
    elif row['ESTU_DEPTO_RESIDE'] in region_pacifica:
        return 'REGION PACIFICA'
    elif row['ESTU_DEPTO_RESIDE'] in region_orinoquia:
        return 'REGION ORINOQUIA'
    else:
        return 'SIN REGION'

df_clean['REGION'] = df_clean.apply(clasifica_region,axis=1)
```


```python
#Finalmente describimos el dataset final que se utilizará para las visualizaciones y el montaje web

print("\nDimensiones df_cleaned: ", df_clean.shape[0], " filas y ", df_clean.shape[1], "columnas")
#print(df_clean.head())
print("\nCOLUMNAS NUEVAS\n")
print(df_clean.info())

print("\nDatos eliminados del estudio: ", 1- (df_clean.shape[0]/datos.shape[0]))
```

    
    Dimensiones df_cleaned:  21998  filas y  42 columnas
    
    COLUMNAS NUEVAS
    
    <class 'pandas.core.frame.DataFrame'>
    Int64Index: 21998 entries, 0 to 15434
    Data columns (total 42 columns):
     #   Column                         Non-Null Count  Dtype  
    ---  ------                         --------------  -----  
     0   ESTU_GENERO                    21998 non-null  object 
     1   ESTU_FECHANACIMIENTO           21998 non-null  object 
     2   PERIODO                        21998 non-null  int64  
     3   ESTU_CONSECUTIVO               21998 non-null  object 
     4   ESTU_DEPTO_RESIDE              21998 non-null  object 
     5   ESTU_MCPIO_RESIDE              21998 non-null  object 
     6   FAMI_ESTRATOVIVIENDA           21998 non-null  object 
     7   FAMI_PERSONASHOGAR             21998 non-null  object 
     8   FAMI_CUARTOSHOGAR              21998 non-null  object 
     9   FAMI_EDUCACIONPADRE            21998 non-null  object 
     10  FAMI_EDUCACIONMADRE            21998 non-null  object 
     11  FAMI_TRABAJOLABORPADRE         21998 non-null  object 
     12  FAMI_TRABAJOLABORMADRE         21998 non-null  object 
     13  FAMI_TIENEINTERNET             21998 non-null  object 
     14  FAMI_TIENECOMPUTADOR           21998 non-null  object 
     15  FAMI_TIENELAVADORA             21998 non-null  object 
     16  FAMI_TIENEHORNOMICROOGAS       21998 non-null  object 
     17  FAMI_TIENESERVICIOTV           21998 non-null  object 
     18  FAMI_TIENEAUTOMOVIL            21998 non-null  object 
     19  FAMI_TIENEMOTOCICLETA          21998 non-null  object 
     20  FAMI_TIENECONSOLAVIDEOJUEGOS   21998 non-null  object 
     21  FAMI_NUMLIBROS                 21998 non-null  object 
     22  FAMI_COMELECHEDERIVADOS        21998 non-null  object 
     23  FAMI_COMECARNEPESCADOHUEVO     21998 non-null  object 
     24  FAMI_COMECEREALFRUTOSLEGUMBRE  21998 non-null  object 
     25  FAMI_SITUACIONECONOMICA        21998 non-null  object 
     26  ESTU_DEDICACIONLECTURADIARIA   21998 non-null  object 
     27  ESTU_DEDICACIONINTERNET        21998 non-null  object 
     28  ESTU_HORASSEMANATRABAJA        21998 non-null  object 
     29  ESTU_TIPOREMUNERACION          21998 non-null  object 
     30  COLE_GENERO                    21998 non-null  object 
     31  COLE_BILINGUE                  21998 non-null  object 
     32  COLE_CARACTER                  21998 non-null  object 
     33  COLE_AREA_UBICACION            21998 non-null  object 
     34  COLE_JORNADA                   21998 non-null  object 
     35  PUNT_LECTURA_CRITICA           21998 non-null  int64  
     36  PUNT_MATEMATICAS               21998 non-null  int64  
     37  PUNT_C_NATURALES               21998 non-null  int64  
     38  PUNT_SOCIALES_CIUDADANAS       21998 non-null  int64  
     39  PUNT_INGLES                    21998 non-null  float64
     40  PUNT_GLOBAL                    21998 non-null  int64  
     41  REGION                         21998 non-null  object 
    dtypes: float64(1), int64(6), object(35)
    memory usage: 7.2+ MB
    None
    
    Datos eliminados del estudio:  0.28953912734554144
    


```python
# Exportamos el dataset final a un archivo csv

df_clean.to_csv("datasetFinal.csv")
```

### Descripción de las variables a usar en las Visualizaciones

#### Variables Geográficas

Nos van a servir tanto para poder filtrar los gráficos, como para poder mostrar la distribución de estudiantes que contestan la encuesta en el mapa de Colombia. Las variables son:

- Departamento
- Municipio
- Región (agrupado de departamentos)


#### Variables Demográficas

Nos servirán tanto para filtrar los gráficos, como para mostrar la distribución de los estudiantes que contestan la encuesta por cada una de las variables. Las más importantes son:

- Estrato de la Vivienda
- Género
- Edad
- Características del colegio de procedencia: ubicación (urbano o rural), si es bilingüe o no

#### Variables de Puntaje (Resultados)

Son los puntajes promedio que se obtienen según las variables filtradas o mostradas en cada gráfico. Responden a las siguientes áreas:

- Lectura Crítica
- Matemáticas
- Ciencias Naturales
- Sociales
- Inglés
- Puntaje Total (la suma de todas las anteriores)


#### Variables de Determinantes Sociales

Variables que permiten analizar si alguna condición social podría influir en el resultado (puntaje) promedio de los estudiantes. Las principales son:

- Educación del Padre y la madre
- Trabajo del Padre y la madre
- Situación Económica
- Si la familia tiene: computadora, acceso a internet, automóvil, motocicleta

