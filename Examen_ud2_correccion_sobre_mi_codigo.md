# UD 2 – Corrección sobre mi código

Cada bloque muestra **mi código** (transcrito de mi hoja) con las marcas de corrección, y debajo **cómo queda corregido**.

Marcas: `# ❌` error · `# ⚠️` mejorable · `# ✅` correcto

---

## 1b. Prioridad de mensajes

### Mi código

```python
if disponibles == 0:
    print("Aforo completo")
elif disponibles < 5:
    print("Últimas entradas disponibles")
elif disponibles >= 5 and disponibles < 15:   # ⚠️ funciona, pero el "disponibles >= 5 and" sobra
    print("Quedan pocas entradas")
else:
    print("Disponibilidad normal")
```

El `elif` ya implica que no se cumplieron las condiciones anteriores, así que si llegamos aquí
`disponibles` ya es ≥ 5.

### Corregido

```python
if disponibles == 0:
    print("Aforo completo")
elif disponibles < 5:
    print("Últimas entradas disponibles")
elif disponibles < 15:
    print("Quedan pocas entradas")
else:
    print("Disponibilidad normal")
```

### 1a (respuesta escrita)

- Mi respuesta: *"Aforo completo"* → ❌
- Correcto: con `disponibles = 0` los tres `if` originales son verdaderos, por lo que salen
  **3 mensajes**: `Aforo completo`, `Últimas entradas disponibles` y `Quedan pocas entradas`.

---

## 2. Sentencias de salto (respuestas escritas)

| Apartado | Mi respuesta | Correcto |
|---|---|---|
| a) | Se mostrará `D004` ❌ | Se muestran `A001` y `C003`. En `D004` el `break` se ejecuta antes del `print`. |
| b) | `continue` sigue el bucle, `break` sale ✅ | Igual (`continue` salta a la siguiente iteración; `break` termina el bucle). |
| c) | Saldría del bucle y escribiría `B002` ❌ | Solo se muestra `A001`: en `B002` hace `break` antes del `print`. |

---

## 3b. Control de excepciones

### Mi código

```python
def pedir_codigo_descuento() -> int:
    codigo: int | None = None

    while codigo is None:          # ✅ el while envuelve al try (en el original era al revés)
        try:                       # ✅ el try-except ahora está DENTRO del while
            codigo = int(input("Código de descuento: "))
        except ValueError:
            ...                    # ⚠️ sin terminar: falta el print del error y el return
```

La idea es correcta: mover `try-except` **dentro** del `while`. Solo faltaba completarlo.

### Corregido

```python
def pedir_codigo_descuento() -> int:
    codigo: int | None = None

    while codigo is None:
        try:
            codigo = int(input("Código de descuento: "))
        except ValueError:
            print("Error: el código debe ser un número entero.")

    return codigo
```

### 3a (respuesta escrita)

✅ Correcto: se muestra el error, no vuelve a pedir el código y devuelve `None`.

---

## 4. Validación de cantidades

### Mi código

```python
def pedir_cantidad() -> int:
    while True:
        try:
            cantidad: int = int(input("Introduce la cantidad de entradas: "))   # ✅
        except ValueError:                                                      # ✅
            print("Error: debes introducir un número entero")                   # ✅
        else:                                                                   # ✅ obligatorio
            if cantidad > 0:                                                    # ✅
                return cantidad                                                 # ✅
            print("Error: debe ser mayor que cero")                             # ✅
```

Todo correcto. Solo un detalle opcional: terminar los mensajes con punto (`.`) por coherencia.

---

## 5. Confirmación de una reserva

### Mi código

```python
def confirmar_reserva() -> bool:
    for i in range(3):                                                   # ⚠️ "i" no se usa → mejor "_"
        respuesta: str = input("¿Confirmas la reserva? (s/n)").strip().lower()   # ❌ falta ": " al final del mensaje
        if respuesta == "s":
            return True
        if respuesta == "n":
            return False
        print("Error: debe responder con "s" o "n"")                     # ❌ comillas dobles dentro de comillas dobles: SyntaxError
    return False                                                         # ✅
```

### Corregido

```python
def confirmar_reserva() -> bool:
    for _ in range(3):
        respuesta: str = input("¿Confirmas la reserva? (s/n): ").strip().lower()
        if respuesta == "s":
            return True
        if respuesta == "n":
            return False
        print('Error: debes responder con "s" o "n".')
    return False
```

---

## 6. Registro de eventos

### Mi respuesta

> El nivel sería WARNING, no es ERROR porque funciona bien, no es INFO porque no es una operación
> normal, no es debug porque no es información de depuración. Irá situado después de actualizar
> ocupadas y recaudación.

✅ Nivel y razonamiento correctos. ❌ **No escribí el código**, y el enunciado lo pedía.

### Añadir

```python
disponibles -= cantidad
# ... ocupadas += cantidad / recaudacion += importe ...

if disponibles < 5:
    logging.warning(
        "Quedan menos de 5 entradas tras reservar %d: disponibles = %d",
        cantidad,
        disponibles,
    )
```

---

## 7. Prueba y depuración

| Apartado | Mi respuesta | Correcto |
|---|---|---|
| a) | Step Over para ir a la siguiente línea y ver las variables en el watch ✅ | Igual. Añadir: no hace falta entrar en `calcular_importe()` porque ya funciona. |
| b) | `recaudacion -= importe` ✅ | Igual: al cancelar se devuelve dinero. |
| c) | 90 € ❌ | 75 − 15 = **60 €** (con `-=` se resta; 90 € era sumar, el error original). |

---

## 8. Aserciones

### Mi código (8a)

```python
if disponible >= 0:                                  # ❌ la variable es "disponibles"
    print("Hay entradas disponible")                 # ❌ no hace falta
else:
    assert("Error: no se puede numero negativo")     # ❌ assert sin condición: un string siempre es True, nunca falla
```

### Corregido

```python
assert disponibles >= 0, "El número de entradas disponibles no puede ser negativo"
```

### 8b y 8c

- b) ✅ Condición falsa → `AssertionError` con su mensaje y el programa se detiene; se usa para condiciones
  que siempre deberían cumplirse. Añadir: es para detectar errores del programador durante el desarrollo.
- c) ✅ No, eso es un fallo del usuario → `if` + `raise` / `try-except`. Añadir: los `assert` se
  desactivan con `python -O`, así que no valen para validar datos de entrada.

---

## 9. Documentación y mantenimiento

- a) ✅ Va dirigida a los programadores y sirve de guía de por qué y para qué está el código.
- b) ⚠️ Mi código:

```python
if disponibles == 0:
    print("Aforo completo")
# Seguir con las demás posibilidades.      # ⚠️ falta la etiqueta TODO
```

Corregido:

```python
if disponibles == 0:
    print("Aforo completo")
# TODO: seguir con las demás posibilidades (últimas entradas, pocas entradas, normal)
```

---

## 10. Filtrado de referencias

### Mi código

```python
def filtrar_referencias(referencias: list[str]) -> str:               # ✅
    """Filtra las referencias de las entradas vendidas durante el día.
    Args:
        referencias: lista de referencia de entrada
    Return:                                                            # ⚠️ es "Returns:"
        cadena con las referencias seleccionadas
    Raise:                                                             # ⚠️ es "Raises:"
        ValueError: si se encuentra alguna referencia vacía
    """
    for referencias in referencias:                                    # ❌ la variable del bucle no puede llamarse igual que la lista
        if referencias = "":                                           # ❌ "=" asigna; comparar es "=="
            raise ValueError: ("Error: no se puede cadena vacía")      # ❌ sintaxis (sobran los ":") y ❌ mensaje distinto al pedido
        if not referencias[0].isdigit() and referencias[0] < "M":      # ✅ la lógica es correcta
                                                                       # ❌ aquí se termina: falta añadir, numerar y return
```

### Corregido

```python
def filtrar_referencias(referencias: list[str]) -> str:
    """Filtra las referencias de las entradas vendidas durante el día.

    Se seleccionan las referencias cuyo primer carácter no es un número y
    es alfabéticamente anterior a "M". Se devuelven numeradas desde 1,
    una por línea.

    Args:
        referencias: lista de referencias de entradas (en mayúsculas).

    Returns:
        Cadena con las referencias seleccionadas, numeradas y una por línea.

    Raises:
        ValueError: si se encuentra alguna referencia vacía.
    """
    seleccionadas: list[str] = []

    for referencia in referencias:
        if referencia == "":
            raise ValueError("Error: se han encontrado referencias de reservas vacías")

        if not referencia[0].isdigit() and referencia[0] < "M":
            seleccionadas.append(f"{len(seleccionadas) + 1}. {referencia}")

    return "\n".join(seleccionadas)
```

Resultado con el ejemplo del enunciado:

```
1. AT555
2. L4059
3. B0002
```