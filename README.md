# Sistema de Gestión Contable: ingeniería inversa y reingeniería

Recuperación del código fuente de una aplicación Java a partir de su `.jar` con JD-GUI, y corrección de cinco errores de cálculo.

**Autor:** Elian Jossue Mendoza Villarroel, Ingeniería de Software, UTEQ

## Contenido

| Ruta | Descripción |
|---|---|
| `SistemaContable/` | Proyecto Java completo (Maven) |
| `SistemaContable.jar` | Aplicación corregida |
| `capturas/` | Capturas del desarrollo |

## Abrir en Apache NetBeans

1. **File > Open Project** y seleccionar la carpeta `SistemaContable`.
2. Clic derecho en el proyecto > **Clean and Build**. La primera vez necesita internet.
3. Clic derecho > **Run**. El `.jar` se genera en `target/SistemaContable.jar`.

Requiere JDK 8 o superior.

## Ejecutar el .jar

```bash
java -jar SistemaContable.jar
```

## Errores corregidos

| Clase | Código original | Código corregido |
|---|---|---|
| `Facturacion` | `subtotal - descuento + subtotal * 0.15D` | `base + base * 0.15D`, con `base = subtotal - descuento` |
| `Descuentos` | `precio + precio * porcentaje / 100.0D` | `precio - precio * porcentaje / 100.0D` |
| `Nomina` | `sueldo + aporte` | `sueldo - aporte` |
| `Inventario` | `stock + vendidos` | `stock - vendidos` |
| `Utilidades` | `ingresos + gastos` | `ingresos - gastos` |
