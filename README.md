# MiniPY

MiniPY es un mini lenguaje de programación e intérprete implementado en Racket con `#lang eopl`. Su archivo principal, `MiniPY.rkt`, incluye el analizador léxico, el analizador sintáctico, la definición del árbol de sintaxis abstracta y el evaluador del lenguaje.

## Autores

- Marcelo Alejandro García Millán
- Carlos Andrés Borja Muñoz
- Natalia Riaños Horta
- Juan José Viáfara Carabalí
- Andrés David Camargo Arcos

## Características implementadas

### Valores y expresiones

- Números enteros y decimales, positivos y negativos.
- Cadenas de texto entre comillas dobles.
- Valores booleanos `@true` y `@false`.
- Identificadores y variables.
- Impresión con `print(expresion)`.
- Secuencias de expresiones con `begin expresion ; expresion end`.
- Bloques de expresión con `bloque { expresion ; expresion }`.

Ejemplos:

```text
-8
3.5
"hola"
print("hola")
begin print("hola") ; print("mundo") end
```

### Operaciones numéricas

MiniPY implementa suma, resta, multiplicación, división, módulo, incremento y decremento:

- Binarias: `+`, `~`, `*`, `/`, `mod`, encerradas en paréntesis.
- Unarias: `add1(expresion)`, `sub1(expresion)`.
- Concatenación de cadenas: `("hola" concat "mundo")`.
- Longitud de cadenas: `longitud("hola")`.

Ejemplos:

```text
(1 + 1)
(8 ~ 3)
(4 * 4)
(8 / 2)
(6 mod 4)
add1(9)
("hola" concat "mundo")
longitud("hola")
```

### Números en otras bases

El lenguaje permite representar y operar números en una base indicada. La representación usa `base <base> (<dígitos>)`; las operaciones aritméticas admiten valores escritos en la misma base.

```text
base 16 (0 1)
(base 16 (0 1) + base 16 (0 1))
(base 8 (1 2) ~ base 8 (1 2))
add1(base 16 (15))
```

### Expresiones booleanas

Las comparaciones disponibles son `<`, `>`, `<=`, `>=`, `==` y `<>`. Las expresiones pueden combinarse con `and`, `or` y `not`.

```text
>(6,5)
==(1,1)
<>(1,3)
and (<(1,0), >=(10,10))
or (<(1,0), >(3,6))
not(==(6,6))
if >(12,3) then 3 else 1 endif
```

### Listas

Las listas son secuencias mutables indexadas desde cero. MiniPY proporciona operaciones para crear, consultar y modificar listas:

- `vacio-lista()`
- `vacio?-lista(expresion)`
- `crear-lista(elem1, elem2, ...)`
- `lista?(expresion)`
- `cabeza-lista(expresion)`
- `cola-lista(expresion)`
- `append-lista(lista1, lista2)`
- `ref-lista(lista, posicion)`
- `set-lista(lista, posicion, valor)`

Una lista literal usa `;` entre elementos: `[1;2;3]`.

```text
crear-lista(12,3,4)
cabeza-lista([3;5;6])
cola-lista([3;5;6])
append-lista([3;5;6],[1;0;2])
ref-lista([3;5;6],2)
set-lista([3;5;6],2,10)
```

### Tuplas

Las tuplas representan colecciones inmutables de valores. Se pueden crear y consultar con:

- `tupla(e1;e2;e3)`
- `vacio-tupla()`
- `vacio?-tupla(expresion)`
- `crear-tupla(e1,e2,e3)`
- `tupla?(expresion)`
- `cabeza-tupla(expresion)`
- `cola-tupla(expresion)`
- `ref-tupla(tupla,posicion)`

```text
tupla(1;2;3)
cabeza-tupla(tupla(1;2;3))
cola-tupla(tupla(1;2;3))
ref-tupla(tupla(1;2;4),3)
```

### Registros

Los registros agrupan valores identificados por nombre:

- Registro literal: `{campo=valor;otro=valor}`
- `crear-registro(campo=valor,otro=valor)`
- `registros?(expresion)`
- `ref-registro(registro,campo)`
- `set-registro(registro,campo,nuevoValor)`

```text
crear-registro(nombre=5,edad=4)
ref-registro({nombre=5;edad=4},edad)
set-registro({nombre=5;edad=4},edad,10)
```

### Condicionales y ciclos

- Condicional: `if condicion then expresion else expresion endif`.
- Secuencia: `begin expresion ; expresion end`.
- Bloque: `bloque { expresion ; expresion }`.
- Ciclo ascendente o descendente:
  `for identificador = inicio to fin do expresion done`
  o `for identificador = inicio downto fin do expresion done`.
- Ciclo `while`: `while(condicion) do expresion end`.

```text
if >(12,3) then 3 else 1 endif
for x = 1 to 7 do print(x) done
while(>(a,0)) do bloque{print(a); actualizar a=sub1(a)} end
```

### Variables, constantes y ligadura local

`variables(...)` crea ligaduras mutables y `constantes(...)` crea ligaduras protegidas contra actualizaciones. Los valores locales se pueden declarar con varios pares separados por `;`.

- Actualización: `actualizar identificador = expresion`.
- Ligadura mutable: `variables(a=4;b=2){ expresion }`.
- Ligadura constante: `constantes(a=14){ expresion }`.

Las listas y otros valores mutables asociados a una constante pueden seguir modificándose mediante sus primitivas, aunque no puede reemplazarse la ligadura ni actualizarse el identificador mediante `actualizar`.

```text
variables(a=4){bloque{actualizar a=(a+9);a}}
constantes(a=14){a}
```

### Procedimientos y recursión

Los procedimientos se crean con `proc(parametros) { expresion }` y se invocan con `invocar(procedimiento(argumentos))`. Para declarar procedimientos recursivos se usa `letrec`.

```text
variables(f = proc(a,b) {(a+b)}; y = 4) {invocar(f(9,y))}

letrec fact(n) =
  if ==(n,0) then 1 else (n * invocar(fact((n~1)))) endif
{invocar(fact(5))}
```

El evaluador implementa cierres léxicos y ambientes recursivos con referencias mutables.

### Programación orientada a objetos

MiniPY incluye clases simples, herencia, campos, métodos, construcción de objetos y llamadas al método de la superclase:

- Declaración: `clase Nombre hereda Super campo campo1 campo campo2 metodo nombre(...) { expresion }`
- Construcción: `new Nombre(argumentos)`
- Método: `send objeto metodo(argumentos)`
- Superclase: `super metodo(argumentos)`
- Referencia al objeto actual: `self`

La clase base es `objeto`. Al crear un objeto se busca y ejecuta el método `init` de la clase correspondiente.

```text
clase carro hereda objeto
  campo numRuedas
  campo marca
  metodo init(marca, numRuedas) {
    bloque{
      actualizar self.marca = marca;
      actualizar self.numRuedas = numRuedas
    }
  }
  metodo conducir(chofer) {chofer}

clase sedan hereda carro
  campo numPuertas
  metodo derrapar(chofer) {
    super conducir(chofer)
  }

new sedan("deportivo",4)
```

## Ejecución

Se necesita Racket con el paquete `eopl`. Desde el directorio del proyecto puede abrirse el entorno o ejecutarse el archivo:

```bash
racket MiniPY.rkt
```

Al cargar el archivo se inicia el bucle interactivo `interpretador`, identificado por el prompt `-->`.

## Organización del proyecto

`MiniPY.rkt` contiene:

- Especificación léxica de espacios, comentarios, identificadores, números y cadenas.
- Gramática del lenguaje mediante `sllgen`.
- Construcción del programa y del árbol de sintaxis abstracta.
- Evaluación de expresiones, procedimientos, ambientes y referencias.
- Primitivas para números, booleanos, listas, tuplas y registros.
- Implementación de clases, herencia, campos y envío de mensajes.
- Parser, scanner y bucle interactivo.