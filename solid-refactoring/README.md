SOLID Refactoring - Order Management System
Análisis de Violaciones a los Principios SOLID

El sistema original OrderManager presenta varias violaciones a los principios SOLID. A continuación se muestran las violaciones identificadas:

1.Violación del Principio de Responsabilidad Única (SRP)

Principio:
Una clase debe tener una sola razón para cambiar.

Problema detectado:
La clase OrderManager realiza varias responsabilidades:

Crear pedidos
Calcular descuentos
Guardar pedidos en memoria
Guardar pedidos en archivo
Enviar notificaciones
Calcular impuestos
Generar reportes

Esto implica que cualquier cambio en la lógica de descuentos, persistencia, notificaciones o generación de reportes obliga a modificar la misma clase.

2️.Violación del Principio Abierto/Cerrado (OCP)

Principio:
Las clases deben estar abiertas para extensión, pero cerradas para modificación.

Problema detectado:
La lógica de descuentos está implementada directamente mediante condiciones dentro del método createOrder():

Si el total es mayor a 1000, se aplica un 10% de descuento.
Si el total es mayor a 5000, se aplica un 15% adicional.

Si se desea agregar nuevas reglas de descuento (por ejemplo: clientes VIP, promociones especiales o descuentos por temporada), sería necesario modificar el código existente.

3️.Violación del Principio de Inversión de Dependencias (DIP)

Principio:
Las clases de alto nivel no deben depender de clases concretas, sino de abstracciones.

Problema detectado:

Dependencia directa de FileWriter para guardar pedidos en archivo.
Uso directo de System.out.println para enviar notificaciones.

Esto genera alto acoplamiento, ya que OrderManager depende directamente de implementaciones específicas.

Si se quisiera:
Cambiar el almacenamiento a base de datos
Enviar notificaciones reales por correo electrónico
Integrar una API externa
Sería necesario modificar la clase principal.

4️.Violación del Principio Abierto/Cerrado en el Cálculo de Impuestos

El método calculateTax() tiene el valor del IVA (19%) directamente codificado.

Si la tasa de impuesto cambia o si se requiere manejar diferentes tipos de impuestos según región o tipo de producto, sería necesario modificar el método.

5️.Diseño Deficiente del Modelo de Datos

Los pedidos se almacenan como una lista de arreglos de tipo String[].

Esto genera:

Uso de índices numéricos poco claros (por ejemplo: o[0], o[3])
Baja legibilidad
Alto riesgo de errores
Falta de encapsulamiento
Ausencia de una clase Order que represente la entidad del negocio

6️.Alto Acoplamiento y Baja Cohesión

La clase combina lógica de negocio, persistencia, notificaciones y presentación (impresión por consola).

Esto provoca:

Dificultad para realizar pruebas unitarias
Dificultad para reutilizar componentes
Alto acoplamiento entre responsabilidades

Conclusión General

El sistema original presenta múltiples problemas de diseño que afectan su mantenibilidad, extensibilidad y escalabilidad.

Se identificaron:
Violaciones al SRP
Violaciones al OCP
Violación del DIP
Diseño deficiente del modelo de datos
Alto acoplamiento
