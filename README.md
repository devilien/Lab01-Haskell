# Laboratorio 2 - Haskell

## 📌 Descripción  
Este laboratorio tiene como objetivo que los estudiantes fortalezcan sus conocimientos relacionados con **Haskell** y la programación funcional.

---

## Ambiente de desarrollo

[Jupyter Haskell](https://mybinder.org/v2/gh/IHaskell/IHaskell/mybinder). 

## 🛠️ Instrucciones Generales  

1. **Fork del repositorio**  
   - Realice un **fork** de este repositorio en su cuenta personal de GitHub.  
   - No realice cambios directamente sobre el repositorio original.

2. **Estructura de carpetas**  
   - Dentro de su fork, cree una carpeta llamada **`lab02/`**.  
   - Cada ejercicio debe resolverse en un archivo **independiente** con el siguiente formato:  
     ```
     lab02/ejercicio01.ipynb
     lab02/ejercicio02.ipynb
     ...
     ```  

3. **Resolución de ejercicios**  
   - Desarrolle los programas en el entorno de programacion indicado en clase.  
   - Una vez finalizados, copie el código a los archivos `.ipynb` correspondientes en su repositorio.  
   - Cada archivo debe contener:
     - La implementación de su solución.  

4. **Buenas prácticas**  
   - Use **nombres de predicados claros y significativos**.
---

## 🚀 Entrega  

- **Plazo**: La entrega debe realizarse a mas tardar el proximo lunes, se habilitara una tarea en Moodle para adjuntar el link del repositorio.

---

## ✅ Criterios de Evaluación  

1. **Correctitud de las soluciones** (funcionalidad de los predicados).  
2. **Cumplimiento de la estructura solicitada** (archivos independientes en `lab01/`).  
3. **Claridad en la codificación** (nombres, comentarios y legibilidad).  
4. **Uso adecuado de variables** (incluyendo variables anónimas donde corresponda).  

---

## 💡 Recomendaciones  

- Revise la documentación oficial de Haskell: [Haskell Documentation](https://www.haskell.org/documentation/).  
- Antes de subir sus archivos, **ejecute y verifique** cada consulta en el compilador en linea.  
- Mantenga su repositorio organizado y actualizado.

---

## Ejercicio 1 - Manejo de listas

1. Definir las siguientes funciones usando recursión.

```  
Retorna la longitud de una lista
miLength :: [a] -> Int

Retorna el último elemento de una lista
miLast :: [a] -> a

Duplica cada elemento de una lista de números
duplicar :: [Int] -> [Int]

Eliminar los elementos pares de una lista
eliminarPares :: [Int] -> [Int]
 ```

2. Define estas mismas funciones pero ahora usando funciones de orden superior como map y filter


---

## Ejercicio 2 - Listas por comprensión

1. Usa comprensión de listas para:

 ```
a. Obtener los cuadrados de los primeros 10 números.

b. Filtrar los divisibles por 3 entre 1 y 30.

c. Generar una lista de pares (x, y) donde x < y y ambos estén en [1..5].

 ```

2. Define una función que devuelva los divisores de un número (usando lista por comprensión):
    ```
     divisores :: Int -> [Int]
     ```

3. Define la función divisoresPropios, crea una función que determine si un número es perfecto (suma de sus divisores propios = número):

  ```
  esPerfecto :: Int -> Bool
  ```

---

## Ejercicio 3 - Funciones de orden superior


1. Reescribe las siguientes funciones sin recursión explícita, usando funciones de orden superior:
   
    ```
    a. Suma de todos los elementos
    sumaLista :: [Int] -> Int
    
    b. Contar cuántos elementos son mayores que 10
    mayoresQue10 :: [Int] -> Int
    
    c. Calcular el producto de una lista de números
    productoLista :: [Int] -> Int

    d. Convierte una lista de grados Celsius a Fahrenheit
    celsiusAFahrenheit :: [Double] -> [Double]

    e. Suma 5 a cada número impar de una lista y deja igual los pares.
    ajustarImpares :: [Int] -> [Int]
    ```
    
2. Define las siguientes funciones usando filter
   ```
   a. Devuelve solo los nombres con más de 5 letras.
   nombresLargos :: [String] -> [String]

   b. Filtra los números negativos de una lista.
   soloNegativos :: [Int] -> [Int]

   c. De una lista de edades, obtiene las que estén entre 18 y 25 años.
   edadesUniversitarios :: [Int] -> [Int]
   ```

3. Define las siguientes funciones usando filter y map
   ```
   a. Dada una lista de precios, sumar IVA (19%) solo a los valores mayores o iguales a 1000.
   agregarIVA :: [Double] -> [Double]

   b. De una lista de palabras, obtener solo las que comienzan con vocal y devolver su longitud.
   longitudesVocales :: [String] -> [Int]

   c. Dada una lista de números, devuelve los cuadrados de los pares.
   cuadradosPares :: [Int] -> [Int]
   ```

4. Define las siguientes funciones usando any o all
   ```
   a. Verifica si algún número en la lista es negativo.
   hayNegativo :: [Int] -> Bool

   b. Verifica si todos los números son pares.
   todosPares :: [Int] -> Bool

   c. Comprueba si todos los nombres empiezan con mayúscula.
   import Data.Char (isUpper)
   nombresCorrectos :: [String] -> Bool
   ```

5. Define las siguientes funciones usando takeWhile o dropWhile
   ```
   a.De una lista ordenada, toma los elementos menores que 100.
   menoresQue100 :: [Int] -> [Int]

   b. Quita los ceros iniciales de una lista.
   sinCerosIniciales :: [Int] -> [Int]
   ```
---

## Ejercicio 4 - Funciones que reciben y retornan funciones

1. Define una funcion que recibe una función que transforma un dato (por ejemplo, conversión de grados Celsius a Fahrenheit),
y lo aplica a una lista de datos.

   ```
   procesarLecturas :: (Double -> Double) -> [Double] -> [Double]
   #Implementa procesarLecturas

   Ejemplo:
   procesarLecturas celsiusAFaranheit [0,12,20]
   ```

2. Define una función que retorne un filtro personalizado:
    ```
   crearFiltro :: (a -> Bool) -> ([a] -> [a])
   #Implementa crearFiltro

   Ejemplo:
   
   soloPares = crearFiltro even
   soloPares [1..10] == [2,4,6,8,10]
    ```

3. Crea una función que genera “verificadores” de rangos.
    ```
    enRango :: Int -> Int -> (Int -> Bool)
    #Implementa enRango

    Ejemplo:
    
    entre5y10 = enRango 5 10
    entre5y10 7   -- True
    ```

4. Genera una función que eleva a una potencia dada.

   ```
   potenciador :: Int -> (Int -> Int)
   #Implementa potenciador

   Ejemplo:

   potencia5 = potenciador 5
   potencia5 7
   ```


## Ejercicio 5 - “El problema de las dos jarras” usando A*

**Objetivo:**

Usar el algoritmo A* para encontrar la secuencia más corta de acciones que permita medir exactamente 4 litros usando dos jarras:

* una de 5 litros,
* otra de 3 litros,
* y una fuente de agua infinita.

**Descripción del problema**

Tienes:

* Jarra A de capacidad 5 L
* Jarra B de capacidad 3 L

**Operaciones posibles:**

* Llenar una jarra completamente.
* Vaciar una jarra.
* Verter el contenido de una jarra en la otra hasta que una se vacíe o la otra se llene.

Estado inicial: (0, 0)

Meta: Estado donde la primera jarra tenga 4 litros, es decir: (4, 0 )

**Representación de estados**

Cada estado es un par (a, b) donde:

* a = litros en la jarra de 5 L
* b = litros en la jarra de 3 L
  
```
type Estado = (Int, Int)
type Nodo = Estado
type Costo = Int
type Grafo = [(Nodo, [(Nodo, Costo)])]
```

Definimos las operaciones válidas desde un estado (a, b):

```
capA, capB :: Int
capA = 5
capB = 3

-- Genera todos los estados alcanzables desde uno dado
vecinos :: Estado -> [(Estado, Costo)]
vecinos (a,b) =
  [ ((capA, b), 1)            -- Llenar jarra A
  , ((a, capB), 1)            -- Llenar jarra B
  , ((0, b), 1)               -- Vaciar jarra A
  , ((a, 0), 1)               -- Vaciar jarra B
  , (transferirAB (a,b), 1)  -- Verter A→B
  , (transferirBA (a,b), 1)  -- Verter B→A
  ]
```

Definir funciones de transicion de estados
```
-- Verter de A a B
-- Definir transferirAB :: Estado -> Estado

-- Verter de B a A
-- Definir transferirBA :: Estado -> Estado
```

Definir una heurística admisible

```
heuristica :: Estado -> Costo
```

Probar la solución con el algoritmo base de A*

```
import Data.List (sortOn)

aStar :: (Nodo -> [(Nodo, Costo)]) -> (Nodo -> Costo) -> Nodo -> Nodo -> [(Nodo, Costo)]
aStar sucesores heuristica inicio meta = buscar [(inicio, 0)] []
  where
    buscar [] _ = []
    buscar ((nodo, costo):cola) visitados
      | nodo == meta = [(nodo, costo)]
      | nodo `elem` visitados = buscar cola visitados
      | otherwise =
          let nuevos = [ (v, costo + c) | (v, c) <- sucesores nodo, v `notElem` visitados ]
              ordenados = sortOn (\(v, c) -> c + heuristica v) (cola ++ nuevos)
          in (nodo, costo) : buscar ordenados (nodo : visitados)

aStar vecinos heuristica inicio meta

```


## Retrospectiva
1. ¿Cuál fue el tiempo total invertido en el laboratorio por cada uno de ustedes? (Horas/Hombre)
2. ¿Cuál es el estado actual del laboratorio? ¿Por qué?
3. ¿Cuál consideran fue el mayor logro? ¿Por qué?
4. ¿Cuál consideran que fue el mayor problema técnico? ¿Qué hicieron para resolverlo?
5. ¿Qué hicieron bien como equipo? ¿Qué se comprometen a hacer para mejorar los resultados?
6. ¿Qué referencias usaron? ¿Cuál fue la más útil? Incluyan citas con estándares adecuados.


# Laboratorio 1 - Introduccion Haskell

## 📌 Descripción  
Este laboratorio tiene como objetivo que los estudiantes fortalezcan sus conocimientos relacionados con **Haskell** y la programación funcional.

---

## 🛠️ Instrucciones Generales  

1. **Fork del repositorio**  
   - Realice un **fork** de este repositorio en su cuenta personal de GitHub.  
   - No realice cambios directamente sobre el repositorio original.  

2. **Estructura de carpetas**  
   - Dentro de su fork, cree una carpeta llamada **`lab01/`**.  
   - Cada ejercicio debe resolverse en un archivo **independiente** con el siguiente formato:  
     ```
     lab01/ejercicio01.ipynb
     lab01/ejercicio02.ipynb
     ...
     ```  

3. **Resolución de ejercicios**  
   - Desarrolle los programas en el entorno de programacion indicado en clase.  
   - Una vez finalizados, cargue el código de los archivos `.ipynb` correspondientes en su repositorio.  
   - Cada archivo debe contener:
     - La implementación de su solución.  

4. **Buenas prácticas**  
   - Use **nombres de predicados claros y significativos**.
---

## 🚀 Entrega  

- **Plazo**: La entrega debe realizarse a mas tardar el proximo lunes, se habilitara una tarea en Moodle para adjuntar el link del repositorio.

---

## ✅ Criterios de Evaluación  

1. **Correctitud de las soluciones** (funcionalidad de los predicados).  
2. **Cumplimiento de la estructura solicitada** (archivos independientes en `lab01/`).  
3. **Claridad en la codificación** (nombres, comentarios y legibilidad).  
4. **Uso adecuado de variables** (incluyendo variables anónimas donde corresponda).  

---

## 💡 Recomendaciones  

- Revise la documentación oficial de Haskell: [Haskell Documentation](https://www.haskell.org/documentation/).  
- Antes de subir sus archivos, **ejecute y verifique** cada consulta en el compilador en linea.  
- Mantenga su repositorio organizado y actualizado.

---

## Ejercicio 1 - Fundamentos básicos y tipos

1. Escribe el codigo correspondiente para concatenar dos listas: [1,2,3] y [4,5]
2. Revisa el tipo de una expresión usando :t, por ejemplo

     ```  
      :t True
      :t "Hola mundo"
      :t [1,2,3]
     ```

   **Pregunta teórica:**
      ¿Qué significa que Haskell sea un lenguaje fuertemente tipado y evaluado perezosamente?

3. Define las siguientes funciones

   a. ``doble :: Int -> Int``. Devuelve el doble de un número.
   
   b. ``esMayorEdad :: Int -> Bool``. Devuelve True si la edad ingresada es mayor o igual a 18.
   
   c. ``areaCirculo :: Float -> Float``. Calcula el área de un círculo dado su radio.
      
      Pista: Usa pi que ya está definido en Haskell.

   **Pregunta de reflexión:**
      ¿Qué diferencias encuentras entre los tipos Int y Float?}

---


## Ejercicio 2 - Listas y operaciones básicas

1. Ejecuta y analiza el resultado de las siguientes funciones sobre listas

   ```
   head [10,20,30,40]
   tail [10,20,30,40]
   take 3 [1..10]
   drop 4 [1..10]
   length [1,2,3,4,5]
   ```
   
**Pregunta:**
¿Qué hace la expresión [1..10] y cómo se relaciona con la evaluación perezosa?

2. Define las siguientes funciones

   a. ``primerElemento :: [a] -> a``. Devuelve el primer elemento de la lista usando patrones.
   
   b. ``productoLista :: [Int] -> Int``. Calcula el producto de todos los elementos de la lista de forma recursiva.
   
   c. ``eliminarNegativos :: [Int] -> [Int]``. Devuelve una lista que contiene solo los números mayores o iguales a 0.

   d. Reto: Implementa ``invertir :: [a] -> [a]``. Para invertir una lista sin usar la función reverse.


---

## Ejercicio 3 - Definición de funciones: composición y casos

1. Define las siguientes funciones:

   a. ``sumaCuadrados :: Int -> Int -> Int``. Que calcule la suma de los cuadrados de dos número, define suma y cuadrado.

   b. ``dobleLista :: [Int] -> [Int]``. Multiplica por 2 cada elemento de una lista usando map y una funcion "duplicar".

      * Averigua cual es la forma mas simple de implementar esto

2. Define las siguientes funciones:

   a. ``clasificarNota :: Int -> String``. Que retorne:

         Menor a 3 → "Reprobado"
         
         Entre 3 y 4 → "En recuperación"
         
         Mayor o igual a 4 → "Aprobado"
         
   b. ``fibonacci :: Int -> Int``


---

## Ejercicio 4 - Evaluación funcional

1. Predice la evaluación paso a paso

   Dada la expresión:

   ``take 5 (map (*2) [1..])``

   a. Predice el resultado sin ejecutarlo.

   b. Luego, ejecútalo y compara tu predicción.

   **Pregunta de análisis:**
   ¿Por qué [1..] no causa un ciclo infinito?


2. Considera la siguiente función: ``misterio x y = if x > 10 then y * 2 else x + y``

   a. Evalua paso a paso ``misterio (5+7) (4*3)``

---

## Ejercicio 5 - Expresiones Lambda

1. Reescribe estas funciones usando lambda:

   a. ``incrementarLista xs = map suma xs``
   
   b. ``filtrarPares xs = filter even xs``

   c. ``sumarTuplas xs = ...``

---


## Retrospectiva
1. ¿Cuál fue el tiempo total invertido en el laboratorio por cada uno de ustedes? (Horas/Hombre)
2. ¿Cuál es el estado actual del laboratorio? ¿Por qué?
3. ¿Cuál consideran fue el mayor logro? ¿Por qué?
4. ¿Cuál consideran que fue el mayor problema técnico? ¿Qué hicieron para resolverlo?
5. ¿Qué hicieron bien como equipo? ¿Qué se comprometen a hacer para mejorar los resultados?
6. ¿Qué referencias usaron? ¿Cuál fue la más útil? Incluyan citas con estándares adecuados.

