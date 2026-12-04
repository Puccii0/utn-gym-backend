# utn-gym-backend

# Trabajo Practico Intermedio

## 1. Eleccion del dominio:
Esta app es del gym "U.T.N: Ultimate Training Nexus", Lo usan los socios adherentes para poder ver las rutinas que los profes les asignan a cada uno de los mismo y ademas los mismos profes lo usan para poder ver el historial y estadisticas de cada socio para poder llevar a cabo un entrenamiento mas personalizado.

## 2. Modelo de datos 

### usuarios 
- nombre: String
- vigenteDesde: Date (Aplica solo a los socios)
- rol: String ("socio" o "profesor")
- cuotaActiva: Boolean (Aplica solo a los socios)
- email: String

### rutinas
- nombre: String
- asignacion: Date
- nivel: ObjectId (referencia a niveles)
- socio: ObjectId (referencia a usuarios)
- profesor: ObjectId (referencia a usuarios)
- ejercicios: Array de objetos
   -ejercicio: ObjectId (referencia a ejercicios)
   -repeticiones: Number
   -peso: Number 
   -series: Number

### niveles
- nombre: String
- descripcion: String 

### ejercicios
- nombre: String
- descripcion: String
- musculo: String

### historialEntrenamientos
  - socio: ObjectId (referencia a usuarios)
  - rutina: ObjectId (referencia a rutinas)
  - fecha: Date
  - ejerciciosRealizados: Array de objetos
      - ejercicio: ObjectId (referencia a ejercicios)
      - seriesCompletadas: Number
      - repeticionesRealizadas: Number
      - pesoUtilizado: Number


## 2. Diagrama y relaciones del modelo 
Este modelo está compuesto por cinco colecciones: usuarios, niveles, ejercicios , rutinas y historialEntrenamientos

las cardinalidades serian:
niveles -> rutinas 1:N 
  - Un nivel puede estar asociado a muchas rutinas, pero cada rutina   tiene su nivel

usuarios (socio) -> rutinas 1:N
  -Un socio puede tener muchas rutinas asignadas, pero cada rutina pertenece a un socio

usuarios (profesor) -> rutinas 1:N
  -Un profesor puede crear muchas rutinas pero cada rutina tiene un profesor responsable 

ejercicios <-> rutinas N:M 
  -Un ejercicio puede aparecer en muchas rutinas y una rutina puede contener muchos ejercicios, esta relacion vive en el array de la rutina, donde cada elemento tiene la referencia al ejercicio

usuarios (socio) -> historialEntrenamientos 1:N
    - El socio puede guardar todos sus registros de entrenamientos previos realizados

rutinas -> historialEntrenamientos 1:N 
    - Una rutina puede aparecer en multiples registros de entrenamientos realizados por el socio

ejercicios -> historialEntrenamientos 1:N 
    -A lo mismo que en las rutinas tambien los ejercicios pueden apareer en los registros guardados en el historial de entrenamientos del socio


## 3. Justificacion de referencias y datos embebidos

### Referencias 
Para las referencias se mantienen separadas las colecciones para evitar que la informacion se duplique y permitan que los datos puedan reutilizarse en diferentes partes de la app.

**Niveles**: Es una coleccion independiente para que se pueden implementar en multiples rutinas, esto significa que se va a poder modificar la descripcion de un nivel sin tener que actualizar las demas rutinas que utilizan el mismo nivel.

**Ejercicios**: Se van a almacenar en una coleccion propia para permitir aparecer en diferentes rutinas. Esto va a poder mantener un catalogo de ejercicios organizados y se evita la repeticion de informacion entre rutinas.

**Historial de entrenamientos**: los campos socio, rutina y los ejercicios dentro del array ejerciciosRealizados utilizan referencias porque esos datos existen por sí solos y pueden aparecer en muchos registros. Por eso, se almacena únicamente su _id en lugar de copiar toda su información en cada documento del historial.

**Usuarios**: Las rutinas usan las referencias a esta coleccion para identificar al socio que se le asigna el entrenamiento y el profesor que le asignó y creó el mismo. Un socio puede tener varias rutinas y un profesor puede crear rutinas para distintos socios. Por eso, las rutinas guardan referencias a los usuarios en lugar de duplicar sus datos. De esta manera, si cambia información como su nombre o email, solo es necesario actualizarla en un único lugar.
    
### Datos embebidos
Para utilizar los datos embebidos se usan en dos partes del modelo:
**Rutinas**: Dentro del array de ejercicios se guardan las series, repeticiones, y peso correspondientes a cada ejercicio pero estos datos solo tienen sentido dentro de una rutina y se van a leer siempre junto a ella. Todos estos datos estan embebidos por que pueden variar dependiendo de la rutina en la que se utilice el mismo ejercicio.

**Historial de entrenamientos**: Dentro del array "ejerciciosRealizados" se guardan los ejercicios que el socio completó durante las sesiones junto con todos los datos que conllevan los ejercicios (series, repeticiones, y peso utilizado). Estos datos se vuelven embebidos ya que pertenecen a un entrenamiento en especifico y debe conservarse como un registro de ese momento en especifico para guardar el progreso y si quiere el socio posteriormente modificar la rutina sin alterar los datos ya guardados.

## 4. Índices
**Colección usuarios:**
- email (único): permite que no se puedan registrar socios con el mismo email y buscarlos por el mismo.

**Colección ejercicios**
- nombre (único): evita que se registren dos ejercicios con el mismo nombre en el catálogo. 
- musculo (simple): permite buscar ejercicios según el grupo muscular que trabajan.

**Colección rutinas**
- socio (simple): permitir encontrar rápidamente todas las rutinas asignadas a un socio.
- profesor (simple): facilitar la consulta de las rutinas creadas por un profesor.
- nivel (simple): permite filtrar las rutinas según su nivel de dificultad. Por ejemplo, consultar todas las rutinas de nivel intermedio.

**Colección niveles**
- nombre (único): evita que existan dos niveles con el mismo nombre, como dos registros de «Principiante».

**Colección historialEntrenamientos**
- socio + fecha (compuesto): permite consultar el historial de un socio y ordenar sus entrenamientos por fecha.  



niveles
  N1: Principiante, Para personas que recién comienzan a entrenar y necesitan aprender la técnica de los ejercicios.
  N2: Intermedio, Para personas que ya tienen experiencia entrenando y dominan los movimientos básicos.
  N3: Avanzado, Para personas con experiencia y buen dominio técnico que realizan entrenamientos de mayor exigencia.

usuarios
  U1: Valentín Pucci, valentin.pucci@gymutn.com, socio, cuotaActiva = true, vigenteDesde = 2022-01-12
  U2: Vasco Arruabarrena, vasco.arruabarrena@gymutn.com, profesor
  U3: Arnold Schwarzenegger, ArnoldSchwarzenegger2@gymutn.com, socio, cuotaActiva = false, vigenteDesde = 2003-03-10


ejercicios
  E1: Sentadilla, Ejercicio para trabajar la fuerza de las piernas, piernas
  E2: Vuelos laterales, Ejercicio para trabajar los hombros, hombros
  E3: Press de banca, Ejercicio para trabajar el pecho, pecho
  E4: Remo sentado, Ejercicio para trabajar la musculatura de la espalda, espalda
  E5: Curl bíceps, Ejercicio para trabajar los biceps, biceps


rutinas
  R1: Piernas y Hombros, 2025-12-12, nivel = N3, socio = U1, profesor = U2
      ejercicios = [E1 (3, 12, 15), E2 (3, 12, 7)]

  R2: Pecho y Espalda, 2025-12-12, nivel = N3, socio = U1, profesor = U2
      ejercicios = [E3 (5, 10, 20), E4 (4, 10, 30)]

  R3: Brazos, 2025-12-12, nivel = N1, socio = U1, profesor = U2 
      ejercicios = [E5 (3, 12, 7) ]

historialEntrenamientos
  H1: socio = U1, rutina = R1, fecha = 2025-12-15
      ejerciciosRealizados = [E1 (3, 10, 12), E2 (3, 12, 7)]

  H2: socio = U1, rutina = R2, fecha = 2025-12-17
      ejerciciosRealizados = [E3 (5, 10, 20), E4 (4, 8, 25)]

  H3: socio = U1, rutina = R3, fecha = 2025-12-19
    ejerciciosRealizados = [E5 (series completadas, repeticiones realizadas, peso utilizado)]



## 5. Documentos de ejemplo

### niveles 
```json
[
  { 
  "_id": "665f1a2b3c4d5e6f7a8b9c01", 
  "nombre": "Principiante", 
  "descripcion": "Para personas que recién comienzan a entrenar y necesitan aprender la técnica de los ejercicios." 
  },
  {
    "_id": "665f1a2b3c4d5e6f7a8b9c02",
    "nombre": "Intermedio",
    "descripcion": "Para personas que ya tienen experiencia entrenando y dominan los movimientos básicos."
  },
  {
    "_id": "665f1a2b3c4d5e6f7a8b9c03",
    "nombre": "Avanzado",
    "descripcion": "Para personas con experiencia y buen dominio técnico que realizan entrenamientos de mayor exigencia."
  }
]
```

### usuarios
```json
[
  {
    "_id": "665f1a2b3c4d5e6f7a8b9e01",
    "nombre": "Valentín Pucci",
    "email": "valentin.pucci@gymutn.com",
    "rol": "socio",
    "cuotaActiva": true,
    "vigenteDesde": "2022-01-12"
  },
  {
    "_id": "665f1a2b3c4d5e6f7a8b9e02",
    "nombre": "Vasco Arruabarrena",
    "email": "vasco.arruabarrena@gymutn.com",
    "rol": "profesor"
  },
  {
    "_id": "665f1a2b3c4d5e6f7a8b9e03",
    "nombre": "Arnold Schwarzenegger",
    "email": "arnoldschwarzenegger2@gymutn.com",
    "rol": "socio",
    "cuotaActiva": false,
    "vigenteDesde": "2003-03-10"
  }
]

```

### ejercicios
```json
[
  {
    "_id": "665f1a2b3c4d5e6f7a8b9d01", 
    "nombre": "Sentadilla", 
    "descripcion": "Ejercicio para trabajar la fuerza de las piernas", 
    "musculo": "piernas"
  },
  {
    "_id": "665f1a2b3c4d5e6f7a8b9d02", 
    "nombre": "Vuelos laterales", 
    "descripcion": "Ejercicio para trabajar los hombros", 
    "musculo": "hombros"
  },
  {
    "_id": "665f1a2b3c4d5e6f7a8b9d03",
    "nombre": "Press de banca", 
    "descripcion": "Ejercicio para trabajar el pecho", 
    "musculo": "pecho"
  },
  {
    "_id": "665f1a2b3c4d5e6f7a8b9d04", 
    "nombre": "Remo sentado", 
    "descripcion": "Ejercicio para trabajar la musculatura de la espalda", 
    "musculo": "espalda"
  },
  {
    "_id": "665f1a2b3c4d5e6f7a8b9d05", 
    "nombre": "Curl bíceps", 
    "descripcion": "Ejercicio para trabajar los bíceps", 
    "musculo": "bíceps"
  }
]
```


### rutinas
```json
[
  {
  "_id": "665f1a2b3c4d5e6f7a8b9f01",
  "nombre": "Piernas y Hombros",
  "asignacion": "2025-12-12",
  "nivel": "665f1a2b3c4d5e6f7a8b9c03",
  "socio": "665f1a2b3c4d5e6f7a8b9e01",
  "profesor": "665f1a2b3c4d5e6f7a8b9e02",
  "ejercicios": [
    {
      "ejercicio": "665f1a2b3c4d5e6f7a8b9d01",
      "series": 3,
      "repeticiones": 12,
      "peso": 15
    },
    {
      "ejercicio": "665f1a2b3c4d5e6f7a8b9d02",
      "series": 3,
      "repeticiones": 12,
      "peso": 7
    }
  ]
  },

  {
  "_id": "665f1a2b3c4d5e6f7a8b9f02",
  "nombre": "Pecho y Espalda",
  "asignacion": "2025-12-12",
  "nivel": "665f1a2b3c4d5e6f7a8b9c03",
  "socio": "665f1a2b3c4d5e6f7a8b9e01",
  "profesor": "665f1a2b3c4d5e6f7a8b9e02",
  "ejercicios": [
    {
      "ejercicio": "665f1a2b3c4d5e6f7a8b9d03",
      "series": 5,
      "repeticiones": 10,
      "peso": 20
    },
    {
      "ejercicio": "665f1a2b3c4d5e6f7a8b9d04",
      "series": 4,
      "repeticiones": 10,
      "peso": 30
    }
  ]
  },

  {
  "_id": "665f1a2b3c4d5e6f7a8b9f03",
  "nombre": "Brazos",
  "asignacion": "2025-12-12",
  "nivel": "665f1a2b3c4d5e6f7a8b9c01",
  "socio": "665f1a2b3c4d5e6f7a8b9e01",
  "profesor": "665f1a2b3c4d5e6f7a8b9e02",
  "ejercicios": [
    {
      "ejercicio": "665f1a2b3c4d5e6f7a8b9d05",
      "series": 3,
      "repeticiones": 12,
      "peso": 7
    }
  ]
  }  
]

```
### historialEntrenamientos
```json
[
  {
    "_id": "665f1a2b3c4d5e6f7a8b9a01",
    "socio": "665f1a2b3c4d5e6f7a8b9e01",
    "rutina": "665f1a2b3c4d5e6f7a8b9f01",
    "fecha": "2025-12-23",
    "ejerciciosRealizados": 
    [
      {
      "ejercicio": "665f1a2b3c4d5e6f7a8b9d01",
      "seriesCompletadas": 3,
      "repeticionesRealizadas": 10,
      "pesoUtilizado": 20
     },
     {
      "ejercicio": "665f1a2b3c4d5e6f7a8b9d02",
      "seriesCompletadas": 3,
      "repeticionesRealizadas": 12,
      "pesoUtilizado": 7
    }
    ]
  },

  {
    "_id": "665f1a2b3c4d5e6f7a8b9a02",
    "socio": "665f1a2b3c4d5e6f7a8b9e01",
    "rutina": "665f1a2b3c4d5e6f7a8b9f02",
    "fecha": "2025-12-15",
    "ejerciciosRealizados": [
      {
      "ejercicio": "665f1a2b3c4d5e6f7a8b9d03",
      "seriesCompletadas": 5,
      "repeticionesRealizadas": 10,
      "pesoUtilizado": 12
     },
     {
      "ejercicio": "665f1a2b3c4d5e6f7a8b9d04",
      "seriesCompletadas": 4,
      "repeticionesRealizadas": 8,
      "pesoUtilizado": 25
    }
    ]
  },
  {
    "_id": "665f1a2b3c4d5e6f7a8b9a03",
    "socio": "665f1a2b3c4d5e6f7a8b9e01",
    "rutina": "665f1a2b3c4d5e6f7a8b9f03",
    "fecha": "2025-12-30",
    "ejerciciosRealizados": [
      {
      "ejercicio": "665f1a2b3c4d5e6f7a8b9d05",
      "seriesCompletadas": 4,
      "repeticionesRealizadas": 10,
      "pesoUtilizado": 7
     }
    ]
  }

]
```


