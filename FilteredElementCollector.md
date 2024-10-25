# Clase FilteredElementCollector en la API de Revit

La clase **FilteredElementCollector** es una herramienta en la API de Revit que permite **buscar y filtrar elementos** dentro de un documento de Revit. Es útil para obtener elementos específicos (como muros, puertas o ventanas) basados en criterios, sin necesidad de seleccionarlos manualmente.

### ¿Para qué se usa?
- Se utiliza para **recuperar elementos** en el modelo basados en filtros.
- Permite **optimizar** la búsqueda y manipulación de datos al trabajar con conjuntos grandes de elementos.

### ¿Diferencias con la Clase Selection?
- **Selection**: Está diseñada para interactuar con la **selección manual** del usuario en la interfaz de Revit.
- **FilteredElementCollector**: Busca y filtra elementos **automáticamente** sin intervención manual.

### Funcionalidad Principal
FilteredElementCollector toma el documento de Revit y aplica uno o más filtros para devolver solo los elementos que coincidan con criterios específicos, como tipo de categoría, clase o vista.

### Métodos importantes

1. **OfClass(Type type)**
   - Filtra los elementos por tipo de clase en Revit.
   - Ejemplo: Recoger solo elementos de la clase `Wall`.

   ```csharp
   FilteredElementCollector collector = new FilteredElementCollector(doc);
   collector.OfClass(typeof(Wall));
   ```
2. **OfCategory(BuiltInCategory category)**

   - Filtra elementos por categoría, como muros, ventanas, o mobiliario.
   - Ejemplo: Seleccionar elementos de la categoría de muros.
   ```csharp
   FilteredElementCollector collector = new FilteredElementCollector(doc);
   collector.OfCategory(BuiltInCategory.OST_Walls);
   ```
3. **WhereElementIsNotElementType()**

   ```csharp
   FilteredElementCollector collector = new FilteredElementCollector(doc);
   collector.WhereElementIsNotElementType();

   ```
3. **ToElements()**
   - Devuelve una lista de elementos basados en los filtros aplicados.
   - Ejemplo: Convertir los resultados de búsqueda en una lista de Element.
   ```csharp
   IList<Element> wallElements = collector.ToElements();

   ```
## Ejemplo Completo
Este ejemplo muestra cómo usar FilteredElementCollector para encontrar solo las instancias de muros en un documento y mostrar sus nombres:
```csharp
  FilteredElementCollector collector = new FilteredElementCollector(doc);
collector.OfClass(typeof(Wall)).WhereElementIsNotElementType();

foreach (Element wall in collector)
{
    TaskDialog.Show("Elemento", $"Nombre del Muro: {wall.Name}");
}

```
