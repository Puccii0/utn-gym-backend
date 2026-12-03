# utn-gym-backend

# Trabajo Practico Intermedio

## 1. Eleccion del dominio:
Esta app es del gym "U.T.N: Ultimate Training Nexus", Lo usan los socios adherentes para poder ver las rutinas que los profes les asignan a cada uno de los mismo y ademas los mismos profes lo usan para poder ver el historial y estadisticas de cada socio para poder llevar a cabo un entrenamiento mas personalizado.

## Modelo de datos (borrador)

### usuarios 
- nombre: String
- vigenteDesde: Date
- rol: String
- cuotaActiva: Boolean
- email: String

### Rutinas:
- nombre: String
- asignacion: Date
- nivel: ObjectId (ref. a niveles)
- socio: ObjectId (referencia a usuarios)
- profesor: ObjectId (referencia a usuarios)
- ejercicios: Array de objetos
  -ejercicio: ObjectId (Ref. a Ejercicios)
  -reps: Number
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

## 4. Indices
**coleccion usuarios:**
email: unico : Permite que no se puedan registrar socios con el mismo email y buscarlos por el mismo

**Colección ejercicios**
- nombre: Único: evita que se registren dos ejercicios con el mismo nombre en el catálogo. 
- musculo: Simple: permite buscar ejercicios según el grupo muscular que trabajan.

**coleccion rutinas**
socio: simple :permitir encontrar rapidamente todas las rutinas asiganadas a un socio
profesor: simple: facilitar la consulta de las rutinas creadas por un profesor
nivel : Normal: permite filtrar las rutinas según su nivel de dificultad. Por ejemplo, consultar todas las rutinas de nivel intermedio.

**Colección niveles**
nombre — Único: evita que existan dos niveles con el mismo nombre, como dos registros de «Principiante».

**coleccion historialEntrenamientos**
socio y fecha:compuesto:permite consultar el historial de un socio y ordenar sus entrenamientos por fecha.  




