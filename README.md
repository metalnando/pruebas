# PRUEBAS CON PYTEST PARA PYTHON

## Crear el entorno virtual

##Instalar librerias

```
pip install pytest
```

| Comandos           | Descripción                     |
| ------------------ | ------------------------------- |
| pip install pytest | libretia para pruebas unitarias |

## Crear archivo con las dependencias
```
pip freeze > requirements.txt
```
## Crear un archico ejemplo.py
```
def suma(a,b):
    return a + b
```
## Crear un archivo de pruebas test_ejemplo.py
```
from ejemplo import suma
def test_suma():
    assert suma(2, 3) == 5
    assert suma(5, 5) == 10
    assert suma(-1, 1) == 0
    assert suma(-1, -1) == -2
```
## Ejecutar la test 
```
pytest
```
