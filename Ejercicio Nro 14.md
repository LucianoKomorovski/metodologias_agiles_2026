### **Ejercicio Práctico: Desarrollo de Cuenta Bancaria con TDD**

**Objetivo:** Desarrollar una aplicación informática utilizando la técnica TDD para gestionar una cuenta bancaria permitiendo abrir una cuenta, realizar depósitos, hacer retiros y transferir fondos.

A continuación, se detalla la resolución estructurada siguiendo el ciclo TDD (Test-Driven Development) solicitado en el enunciado, utilizando Python y su módulo `unittest`.

---

#### **Etapa 1: Especificación y prueba inicial**

**1. Especificación de requisitos básicos:**

- **Apertura de cuenta:** Se debe poder crear una cuenta con un número identificador y un saldo inicial (que no puede ser negativo).
- **Depósito:** Se debe poder sumar un monto positivo al saldo actual.
- **Retiro:** Se debe poder restar un monto del saldo, siempre y cuando haya fondos suficientes.
- **Transferencia:** Se debe poder retirar un monto de una cuenta origen y depositarlo en una cuenta destino.

**2. Prueba inicial (Creación y saldo):**
Siguiendo TDD, primero escribimos el test para crear la cuenta y verificar su saldo inicial.

```python
# archivo: test_banco.py (Fragmento de Etapa 1)
import unittest
from banco import CuentaBancaria

class TestCuentaBancaria(unittest.TestCase):
    def test_crear_cuenta_y_obtener_saldo(self):
        # Prueba inicial: crear instancia y obtener saldo
        cuenta = CuentaBancaria(numero_cuenta="12345", saldo_inicial=1000.0)
        self.assertEqual(cuenta.obtener_saldo(), 1000.0)
        self.assertEqual(cuenta.numero, "12345")

import unittest
from banco import CuentaBancaria, FondosInsuficientesError, CuentaInexistenteError

class TestCuentaBancaria(unittest.TestCase):

    def setUp(self):
        # Se ejecuta antes de cada test para tener un entorno limpio
        self.cuenta_origen = CuentaBancaria("001", 5000.0)
        self.cuenta_destino = CuentaBancaria("002", 1000.0)

    # --- ETAPA 2: Funcionalidades Básicas ---

    def test_apertura_cuenta_correcta(self):
        self.assertEqual(self.cuenta_origen.obtener_saldo(), 5000.0)

    def test_realizar_deposito(self):
        self.cuenta_origen.depositar(1500.0)
        self.assertEqual(self.cuenta_origen.obtener_saldo(), 6500.0)

    def test_realizar_retiro(self):
        self.cuenta_origen.retirar(2000.0)
        self.assertEqual(self.cuenta_origen.obtener_saldo(), 3000.0)

    def test_transferir_fondos(self):
        self.cuenta_origen.transferir(1000.0, self.cuenta_destino)
        self.assertEqual(self.cuenta_origen.obtener_saldo(), 4000.0)
        self.assertEqual(self.cuenta_destino.obtener_saldo(), 2000.0)

    # --- ETAPA 3 y 4: Casos Límite y Cobertura ---

    def test_retiro_sin_fondos_suficientes(self):
        # Verifica caso específico: intentar retirar más dinero del disponible
        with self.assertRaises(FondosInsuficientesError):
            self.cuenta_origen.retirar(6000.0)

    def test_transferencia_a_cuenta_inexistente(self):
         # Verifica caso específico: transferir fondos a una cuenta inexistente
        with self.assertRaises(CuentaInexistenteError):
            self.cuenta_origen.transferir(500.0, None)

    def test_deposito_monto_negativo(self):
        # Caso límite para garantizar comportamiento correcto
        with self.assertRaises(ValueError):
            self.cuenta_origen.depositar(-500.0)

    def test_apertura_saldo_negativo(self):
        with self.assertRaises(ValueError):
            CuentaBancaria("003", -100.0)

# Excepciones personalizadas producto de la refactorización
class FondosInsuficientesError(Exception):
    pass

class CuentaInexistenteError(Exception):
    pass

class CuentaBancaria:
    def __init__(self, numero_cuenta, saldo_inicial=0.0):
        if saldo_inicial < 0:
            raise ValueError("El saldo inicial no puede ser negativo.")
        self.numero = numero_cuenta
        self.saldo = saldo_inicial

    def obtener_saldo(self):
        return self.saldo

    def depositar(self, monto):
        if monto <= 0:
            raise ValueError("El monto a depositar debe ser mayor a cero.")
        self.saldo += monto

    def retirar(self, monto):
        if monto <= 0:
            raise ValueError("El monto a retirar debe ser mayor a cero.")
        if monto > self.saldo:
            raise FondosInsuficientesError("Fondos insuficientes para realizar el retiro.")
        self.saldo -= monto

    def transferir(self, monto, cuenta_destino):
        if not isinstance(cuenta_destino, CuentaBancaria):
            raise CuentaInexistenteError("La cuenta destino no es válida o no existe.")

        # Reutilizamos los métodos internos (Refactorización)
        self.retirar(monto)
        cuenta_destino.depositar(monto)
```
