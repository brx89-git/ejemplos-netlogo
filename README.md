# Solucion examen simulacro

Modele una flota de camiones recolectores (turtles) en una ciudad (patches) para evaluar  si conviene operar con un único centro de acopio central o descentralizar la operación con puntos de transferencia. 

Reglas del Modelo e Interfaz (NetLogo) 

-Controles: Cree deslizadores para numero-camiones (2 a 10), capacidad-camion (10 a 40) y un interruptor modo-descentralizado?. 

-Recolección: En cada tick, el 5% de los patches de calle incrementan su basura en 1 (máximo 5). Los camiones parten vacíos, buscan el patch vecino con más basura y la recolectan hasta llenar su capacidad, momento en que van a descargar. 

-Política de botadero: Si modo-descentralizado? es false, solo opera un centro en (0, 0). Si es true, se suman 4 puntos de botadero en las esquinas y los camiones descargan en el más cercano (min-one-of). 

-Costos: Cada camión gasta 1 unidad de combustible por patch avanzado, y cada botadero tiene un costo de 50 unidades de mantenimiento cada 100 ticks.

-Crear el modelo en NetLogo

Creamos las variables globales

```netlogo
globals [
  costo-combustible
  costo-mantenimiento
  costo-total
  basura-recolectada
  centros-acopio
]
```

Los agentes patches (parcelas) tendran propiedades (es-calle?, es-botadero?, basura), donde es-calle? es un valor booleano que tedermina si la parcela es calle o no, es-botadero? es otro valor booleano que determina si esta parcela es un botadero de basura o no, y la variable basura en un numero entero que representa la cantidad de basura acumulada, la probabilidad de generar basura en calle para este modelo es de 0.05, si estamos dentro de esa probabilidad entonces la variables basura se incrementa en una unidad.

```netlogo
patches-own [
  es-calle?
  es-botadero?
  basura
]
```

Los agentes moviles (turtles) seran lo camiones, y tendran las propiedes carga-actual y estado, la variable carga-actual es un numero que representa la cantidad de basura que recogio el camion, esta se incrementa deacuerdo a la cantidad de basura que recoge, y la variable estado es un valor booleano que representa si un camion esta cargando basura o esta descargando basura.

```netlogo
turtles-own [
  carga-actual
  estado ; "recolectando" o "descargando"
]
```

A continuacion creamos la funcion setup, asignamos valores a las variables globales: costo-combustible, esta variable deine el costo de transporte de un camion, si el camion se mueve entre parcelas esta variable se reduce, la variable global costo-mantenimiento es el costo de mantenimiento de un botadero, para este modelo el tiempo sera de 100 ticks, la variable costo-total es es la suma de todos los costos, la varieble global basura-recolectada es la cantidad de basura acumulada en los botaderos.
Las funciones crear-ciudad, crear-centros-botadero y crear-camiones crean la ciudad, los centros de botaderos que los podemos llamar simplemente botaderos y los camiones recogedores de basura.  

```netlogo
to setup
  clear-all
  set costo-combustible 0
  set costo-mantenimiento 0
  set costo-total 0
  set basura-recolectada 0
  
  crear-ciudad
  crear-centros-botadero
  crear-camiones
  
  reset-ticks
end
```

Para la funcion crear-ciudad se toma 8 parcelas en X e Y, es decir una dimension de 8x8 para representar un area de viviendas y luego se toma las parcelas fuera de esta area como calles, para este modelo se tiene 32x32 parcelas, entonces se tendra 16 areas de viviendas, para este proceso se utiliza la instruccion mod, si se desea tener mas areas de viviendas se puede utilizar un numero menor a 8.

```netlogo
to crear-ciudad
  ask patches [
    set basura 0
    set es-botadero? false
    ifelse (pxcor mod 8 = 0 or pycor mod 8 = 0) [
      set es-calle? true
      set pcolor gray + 2
    ] [
      set es-calle? false
      set pcolor black ; Edificios / manzanas
    ]
  ]
end
```

La funcion crear-centros-botaderos crearara botaderos, se crea un centro de botadero como minimo en el centro del mapa (0, 0) podemos llamarlo la central de botaderos, de acuerdo a la variable descentralizado?, si esta es verdadero entonces se creara 4 centros de botaderos, uno en cada esquna del mapa, y si tiene el valor de falso entonces no se crearan los centros de botaderos en las esquinas.

```netlogo
to crear-centros-botadero
  ; Centro principal en (0, 0)
  ask patch 0 0 [
    set es-botadero? true
    set es-calle? true
    set pcolor blue
  ]
  
  ; Si está descentralizado, activamos las 4 esquinas
  if modo-descentralizado? [
    ask (patch-set patch min-pxcor min-pycor
                   patch min-pxcor max-pycor
                   patch max-pxcor min-pycor
                   patch max-pxcor max-pycor) [
      set es-botadero? true
      set es-calle? true
      set pcolor cyan
    ]
  ]
  
  set centros-botadero patches with [es-botadero?]
end
```

La funcion crear-camiones crea los camiones (turtles) con una figura personalizada "truck" y con un tamaño de 1.5 en escala, inicialmente al craer un camion no tiene carga y esta en estado recolectando y comienza en el entro del mapa (0,0) (central de botaderos)

```netlogo
to crear-camiones
  create-turtles numero-camiones [
    set shape "truck"
    set color yellow
    set size 1.5
    set carga-actual 0
    set estado "recolectando"
    move-to patch 0 0
  ]
end
```

La siguiente imagen muestra la interfaz con la variable descentralizacion = false
![vista del modelo](Captura2.PNG)

La siguiente imagen muestra la interfaz con la variable descentralizacion = true
![vista del modelo](Captura1.PNG)

En la funcion go se tiene la funcion que generara la basura durante los ticks, y realizara una tarea con los camiones, recoger basura o descargar la basura, leugo llamara a la funcion calcular-costos.

```netlogo
to go
  generar-basura
  ask turtles [
    ifelse estado = "recolectando" [
      recolectar
    ] [
      ir-a-descargar
    ]
  ]
  calcular-costos
  tick
end
```

La funcion generar-basura generara la basura en las calles con la probabilidad de 0.05 como se menciono a un principio, si se genera basura en la calle la parcelas cambiaran el tono del color, se pondran cada vez a medida que se incrementa la basura a un cafe mas intenso.

```netlogo
to generar-basura
  ask patches with [es-calle? and not es-botadero?] [
    if random-float 1.0 < 0.05 and basura < 5 [
      set basura basura + 1
      actualizar-color-calle
    ]
  ]
end
```

La funcion actualizar-color-calle es la funcion que actualiza el color en cada parcela

```netlogo
to actualizar-color-calle
  ; Cambia el tono según la cantidad de basura acumulada
  ifelse basura = 0 [
    set pcolor gray + 2
  ] [
    set pcolor scale-color brown basura 6 0
  ]
end
```

La funcion recolectar es la funcion que realiza el proceso de recoger basura, si hay basura en la parcela donde esta un camion y su carga actual es menor que su capacidad de carga entonces realiza en recojo, si la carga actual es mayor que su capacidad entonces el camion pasa a un estado de descargando y se pone de color anaranjado, la instruccion stop detiene inmediatamente la funcion recolectar, es equivalente a la instruccion return de python, y si la carga actual del camion es menor que si capacidad de carga entonces busca la parcela que tiene mas basura let vecinos-calle neighbors with [es-calle?], let mejor-vecino max-one-of vecinos-calle [basura], y si las parcelas vecinas donde esta el camion no tienem basura entonces la instruccion face hace que gire sobre su propio eje de forma aleatoria sobre uno de los cuatro posibles parcelas que lo rodean y avance a una parcela vecina, al realizar este proceso el costo de combustible se incrementa.

```netlogo
to recolectar
  ; Si hay basura en el patch actual, la recoge hasta llenar su capacidad
  if [basura] of patch-here > 0 and carga-actual < capacidad-camion [
    let espacio-disponible capacidad-camion - carga-actual
    let cantidad-a-recoger min list ([basura] of patch-here) espacio-disponible
    
    set carga-actual carga-actual + cantidad-a-recoger
    ask patch-here [
      set basura basura - cantidad-a-recoger
      actualizar-color-calle
    ]
  ]
  
  ; Si ya se llenó, cambia de estado para ir a descargar
  if carga-actual >= capacidad-camion [
    set estado "descargando"
    set color orange
    stop
  ]
  
  ; Busca el patch vecino de calle con más basura
  let vecinos-calle neighbors with [es-calle?]
  let mejor-vecino max-one-of vecinos-calle [basura]
  
  ifelse mejor-vecino != nobody and [basura] of mejor-vecino > 0 [
    face mejor-vecino
  ] [
    ; Si los vecinos no tienen basura, gira aleatoriamente por las calles
    let opciones-calle neighbors4 with [es-calle?]
    if any? opciones-calle [
      face one-of opciones-calle
    ]
  ]
  
  ; Avanza 1 patch y consume combustible
  if [es-calle?] of patch-ahead 1 [
    fd 1
    set costo-combustible costo-combustible + 1
  ]
end
```

la funcion ir-a-descargar realiza el proceso de que un camion busque el botadero mas cercano con la instruccion [distance myself], si el camion se encuentra en el botadero se incrementa la variable basura-recolectada con la carga-actual del camion, el camion pasa al estado recolectando y cambia de color a amarillo, y si no esta en el botadero el camion avanza una parcela que sea calle y su costo de combustible aumenta.

```netlogo
to ir-a-descargar
  ; Encuentra el centro de botadero más cercano
  let destino min-one-of centros-botadero [distance myself]
  
  ifelse patch-here = destino [
    ; Descarga toda la basura
    set basura-recolectada basura-recolectada + carga-actual
    set carga-actual 0
    set estado "recolectando"
    set color yellow
  ] [
    ; Se dirige hacia el centro de acopio respetando las calles
    face destino
    let pasos-posibles neighbors with [es-calle?]
    let mejor-paso min-one-of pasos-posibles [distance destino]
    
    if mejor-paso != nobody [
      move-to mejor-paso
      set costo-combustible costo-combustible + 1
    ]
  ]
end
```

La funcion calcular-costos actualiza los costos de combustible y mantenimiento cada 100 ticks de los camiones, 

```netlogo
to calcular-costos
  ; Cada 100 ticks se cobra 50 por cada botadero
  if ticks > 0 and ticks mod 100 = 0 [
    set costo-mantenimiento costo-mantenimiento + (50 * count centros-botadero)
  ]
  set costo-total costo-combustible + costo-mantenimiento
end
```

# SIMULACION
Al ejecuar los ticks se puede ver la simulacion del modelo

Simulacion con la variable descentralizado? = false, solo se tiene un centro de botadero justo en el centro del mapa

![Simulación en NetLogo](Animation2.gif)







Simulacion con la variable descentralizado? = true, se tiene en las cuatro esquinas 4 centros de botadero extras de color celeste

![Simulación en NetLogo](Animation.gif)



# Analisis de Datos

Vamos a evaluar dos politicas para esta simulacion, utilizaremos 2, 4, 6, 8, 10 camiones de recojo de basura, y utilizaremos una sola central de botadero y cinco centrales de botaderos (decentralizado). Utilizaremos 500 ticks y 5 replicas.

Para crear el experimento presionamos ctrl+shit+b o dirigirse a herramientas > analizador de comportamientos, creamos el siguiente experimento:

![vista del modelo](experimento1.PNG)

A continuacion le damos a ejecutar y exportamos los resultados en un archivo .csv como TABLAS, elegimos la segunda opcion.

![vista del modelo](experimento2.PNG)

Para tener los datos calculados de la eficiencia filtraremos datos de las columnas del archivo .csv con pandas de python

```python
import pandas as pd

# cargar los datos saltando las 6 filas de metadatos de NetLogo
df = pd.read_csv("experimento_costo_eficiencia.csv", skiprows=6)

# filtrar únicamente los registros finales en el tick 500
df_final = df[df["[step]"] == 500].copy()

# calcular la relación costo-eficiencia con los nombres originales
df_final["costo_eficiencia"] = (
    df_final["costo-total"] / df_final["basura-recolectada"]
)

# agrupar por modo-descentralizado? y mostrar el promedio
resultado = df_final.groupby("modo-descentralizado?")["costo_eficiencia"].mean()

print("=== COSTO-EFICIENCIA POR POLÍTICA (TICK 500) ===")
print(resultado)
```

Para este experimiento se tiene la siguiente salida donde se puede ver que la mejor politica en cuanto a costo-eficiena es la centralizacion de los botaderos, es decir un solo botadero, ya que el costo promedio por unidad de basura recolectada es de 1.7668 unidades., es decir que se gasta menos por la basura recolectada, en este modelo de simulacion no se utilizo como referencia una modena en particular solo se tomo la cuantificacion.

![Simulación en NetLogo](salida_codigo.gif)