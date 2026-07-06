### **1. Análisis de Requerimientos**

**Ejercicio 1: Requisitos del sistema de inventario**

- **Requisitos Funcionales (RF):**
  - **RF1:** El sistema debe permitir registrar, editar, eliminar y consultar productos (CRUD).
  - **RF2:** Cada producto debe tener asignado un Código SKU único, nombre, descripción, precio y cantidad en stock.
  - **RF3:** El sistema debe descontar automáticamente el stock al registrar una salida o venta.
  - **RF4:** El sistema debe generar una alerta visual cuando el stock de un producto llegue a un umbral mínimo predefinido.
- **Requisitos No Funcionales (RNF):**
  - **RNF1 (Tecnología):** El backend debe estar desarrollado en Python para facilitar la integración de lógicas de negocio complejas.
  - **RNF2 (Persistencia):** Los datos deben almacenarse en una base de datos relacional (SQL) asegurando la integridad referencial.
  - **RNF3 (Seguridad):** El acceso al sistema debe estar restringido mediante autenticación de usuarios (login/password).

**Ejercicio 2: Caso de Uso "Agregar un nuevo producto"**

| Atributo              | Descripción                                                                                                                                                                                                                                                                                                                                                                                         |
| :-------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actor**             | Administrador de Inventario                                                                                                                                                                                                                                                                                                                                                                         |
| **Precondición**      | El administrador debe haber iniciado sesión en el sistema.                                                                                                                                                                                                                                                                                                                                          |
| **Flujo Principal**   | 1. El actor selecciona la opción "Nuevo Producto".<br>2. El sistema muestra un formulario en blanco.<br>3. El actor ingresa: nombre, SKU, precio y stock inicial.<br>4. El actor presiona "Guardar".<br>5. El sistema valida que el SKU no exista y que los campos numéricos sean positivos.<br>6. El sistema guarda el producto en la base de datos.<br>7. El sistema muestra un mensaje de éxito. |
| **Flujo Alternativo** | 5a. Si el SKU ya existe, el sistema muestra un error y pide cambiar el código.                                                                                                                                                                                                                                                                                                                      |
| **Postcondición**     | El nuevo producto queda registrado y disponible para consultas.                                                                                                                                                                                                                                                                                                                                     |

---

### **2. Diseño del Sistema**

**Ejercicio 3: Diagrama de Flujo de Datos (DFD - Nivel 0)**

- **Entidad Externa:** Usuario / Administrador.
- **Proceso Central:** Sistema de Gestión de Inventario.
- **Almacén de Datos:** Base de Datos Relacional de Inventario.
- **Flujo:** El _Administrador_ envía "Datos del nuevo producto" al _Proceso Central_. El _Proceso Central_ valida y envía la "Transacción de inserción" al _Almacén de Datos_. El _Almacén de Datos_ devuelve la "Confirmación de registro", que el _Proceso Central_ transforma en una "Alerta de éxito" para el _Administrador_.

**Ejercicio 4: Interfaz de usuario (Pantalla de Inicio)**
La pantalla de inicio (Dashboard) se estructura en tres secciones principales:

- **Barra Lateral (Sidebar):** Menú de navegación con enlaces a "Dashboard", "Productos", "Entradas/Salidas", "Reportes" y "Configuración".
- **Cabecera (Header):** Barra superior con el nombre del usuario logueado, botón de cierre de sesión y una barra de búsqueda global por SKU.
- **Área de Contenido:**
  - Fila superior con 3 "Tarjetas de KPI": Total de Productos, Valor total del inventario, Productos con stock bajo.
  - Sección central: Una tabla con los "Últimos 5 productos agregados" mostrando Columnas (ID, Nombre, SKU, Stock Actual).

---

### **3. Diseño del Programa**

**Ejercicio 5: Arquitectura**
Se elegirá la **Arquitectura MVT (Model-View-Template)** utilizando el framework Django.

- **Justificación:** Permite un desarrollo ágil y estructurado. El ORM integrado facilita enormemente la gestión de la base de datos relacional mediante modelos orientados a objetos, agilizando el mapeo de tablas (JPQL/SQL). Además, la separación de responsabilidades asegura que la lógica de negocio (Views/Models) no se mezcle con la interfaz (Templates), facilitando el mantenimiento a largo plazo y la escalabilidad del proyecto.

**Ejercicio 6: Diseño de la base de datos (Esquema SQL)**

- **Tabla `Categoria`**: `id` (PK), `nombre` (VARCHAR), `descripcion` (TEXT).
- **Tabla `Producto`**: `id` (PK), `sku` (VARCHAR, UNIQUE), `nombre` (VARCHAR), `precio` (DECIMAL), `stock` (INT), `categoria_id` (FK referenciando a `Categoria.id`).

---

### **4. Diseño y Lógica**

_Nota: Implementado bajo los conceptos del Diagrama de Clases (Modelos) y Diagrama de Secuencia (Interacción de la vista)._

**Ejercicio 7: Implementación de la funcionalidad**
Implementación del modelo (Clase) de dominio en Python:

```python
from django.db import models

class Producto(models.Model):
    sku = models.CharField(max_length=50, unique=True)
    nombre = models.CharField(max_length=150)
    precio = models.DecimalField(max_digits=10, decimal_places=2)
    stock = models.IntegerField()

    def __str__(self):
        return f"{self.sku} - {self.nombre}"
```

**Ejercicio 8: Implementación de la lógica de negocio**
Implementación de la validación y guardado en la capa de control/servicio:

```python
from django.core.exceptions import ValidationError

def agregar_producto(sku, nombre, precio, stock):
    # Lógica de negocio: validaciones antes de guardar
    if precio < 0:
        raise ValidationError("El precio no puede ser negativo.")
    if stock < 0:
        raise ValidationError("El stock inicial no puede ser negativo.")

    # Creación del objeto si pasa las validaciones de negocio
    nuevo_producto = Producto(sku=sku, nombre=nombre, precio=precio, stock=stock)
    nuevo_producto.save() # Impacta en la BD SQL
    return nuevo_producto
```

---

### **5. Pruebas**

**Ejercicio 9: Pruebas Unitarias**
Se aísla la función de negocio para validar sus reglas:

```python
from django.test import TestCase
from .models import Producto
from .services import agregar_producto
from django.core.exceptions import ValidationError

class ProductoUnitTests(TestCase):
    def test_falla_precio_negativo(self):
        """Verifica que el sistema rechace un producto con precio menor a cero."""
        with self.assertRaises(ValidationError):
            agregar_producto(sku="123", nombre="Monitor", precio=-500, stock=10)
```

**Ejercicio 10: Pruebas de Integración**
Verifica el flujo completo (Request HTTP -> Vista -> Lógica -> Base de Datos -> Response HTTP).

```python
class ProductoIntegrationTests(TestCase):
    def test_flujo_agregar_producto(self):
        # Simulamos un POST request desde el formulario del frontend
        response = self.client.post('/inventario/nuevo/', {
            'sku': 'PROD-001',
            'nombre': 'Teclado Mecánico',
            'precio': '45000',
            'stock': '15'
        })
        # Verificamos la redirección (éxito) y que impactó en la BD
        self.assertEqual(response.status_code, 302)
        self.assertTrue(Producto.objects.filter(sku='PROD-001').exists())
```

---

### **6. Despliegue del Programa**

**Ejercicio 11: Plan de Despliegue**

1.  **Aprovisionamiento de Infraestructura:** Configurar un servidor virtual (VPS/Cloud) con un sistema operativo Linux.
2.  **Entorno de Ejecución:** Instalar dependencias del sistema, Python, PostgreSQL y Nginx como proxy inverso.
3.  **Contenedorización (Opcional pero recomendado):** Configurar Docker y Docker Compose para empaquetar la aplicación, garantizando paridad entre desarrollo y producción.
4.  **Integración Continua (CI/CD):** Configurar un pipeline en GitHub Actions que corra los tests automáticamente. Si pasan, hacer un _pull_ del código en el servidor.

**Ejercicio 12: Despliegue en Servidor de Producción (Pasos conceptuales)**

- Conectarse al servidor vía SSH.
- Descargar la última versión del código desde el repositorio.
- Ejecutar las migraciones de la base de datos para mapear los nuevos modelos: `python manage.py migrate`.
- Recolectar archivos estáticos (CSS/JS): `python manage.py collectstatic`.
- Reiniciar el servicio de aplicación (ej. Gunicorn o el contenedor Docker) para aplicar los cambios en vivo.

---

### **7. Mantenimiento**

**Ejercicio 13: Plan de Mantenimiento**

- **Preventivo:** Actualización periódica de librerías y dependencias para evitar vulnerabilidades de seguridad. Configuración de copias de seguridad (backups) automatizadas diarias de la base de datos relacional.
- **Correctivo:** Monitoreo de logs de errores del servidor web y del framework para identificar fallos reportados por los usuarios o caídas del sistema.

**Ejercicio 14: Corrección de errores (Ejemplo práctico)**
_Problema detectado:_ Al modificar el stock simultáneamente por dos usuarios, se produce una condición de carrera (race condition) y el inventario queda mal calculado.
_Corrección:_ Implementar expresiones SQL a nivel de base de datos en la lógica, en lugar de calcularlo en memoria de Python.

```python
# Hotfix implementado en la actualización de stock
from django.db.models import F

def descontar_stock(producto_id, cantidad):
    Producto.objects.filter(id=producto_id).update(stock=F('stock') - cantidad)
```

---

### **8. Nos preparamos para nuevos retos**

**Ejercicio 15: Equipo para un dominio de Inteligencia Artificial Generativa**
Para adaptar el ciclo de vida en cascada a un proyecto de IA (donde los requerimientos suelen ser más experimentales), el equipo debería estructurarse de la siguiente manera:

- **Líder de Proyecto / Product Manager:** Define el alcance funcional y los KPIs de éxito del modelo.
- **Data Engineer (Ingeniero de Datos):** Encargado de la fase de Análisis y Diseño de datos. Recopila, limpia y estructura el dataset necesario para el entrenamiento o contexto.
- **Ingeniero de IA / MLOps:** Responsable del Diseño del Programa y Pruebas. Implementa y afina los modelos fundacionales, gestiona el flujo de _prompts_ y evalúa las alucinaciones del modelo.
- **Desarrollador Backend:** Encargado del Diseño de Interfaz/Lógica. Construye las APIs que comunican la aplicación web con el motor de Inteligencia Artificial.
- **Ingeniero DevOps:** Especializado en el Despliegue y Mantenimiento de infraestructuras que soportan alto consumo computacional (GPUs), gestionando la latencia de las respuestas.
