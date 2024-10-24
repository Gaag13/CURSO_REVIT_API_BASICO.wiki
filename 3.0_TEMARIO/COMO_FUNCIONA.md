# ¿Cómo se conecta Visual Studio con la API de Revit?

Para desarrollar complementos personalizados para Revit utilizando la **API de Revit**, usamos **Visual Studio** como nuestro entorno de desarrollo integrado (IDE). Este proceso permite crear aplicaciones o herramientas específicas que amplían las funcionalidades nativas de Revit. A continuación, se describe cómo funciona esta conexión y cómo se generan los **add-ins** que Revit puede cargar.

## 1. **Configuración del entorno en Visual Studio**
Visual Studio es una plataforma de desarrollo que permite a los desarrolladores escribir, compilar y depurar código en diferentes lenguajes. En el caso de Revit, utilizamos **C#** o **VB.NET** para interactuar con su API.

### Pasos básicos para configurar el entorno:
1. **Crear un nuevo proyecto en Visual Studio**:
   - Abre Visual Studio y selecciona **Nuevo Proyecto**.
   - Elige un **Proyecto de Biblioteca de Clases (.NET Framework)**, ya que Revit se ejecuta sobre la plataforma .NET.
   
2. **Agregar referencias a la API de Revit**:
   - Para que tu proyecto pueda interactuar con Revit, es necesario agregar referencias a las bibliotecas de la **API de Revit**. Estas bibliotecas están ubicadas en la carpeta de instalación de Revit:
     ```
     C:\Program Files\Autodesk\Revit 2021\RevitAPI.dll
     C:\Program Files\Autodesk\Revit 2021\RevitAPIUI.dll
     ```
   - Agrega estos archivos **.dll** como **referencias** a tu proyecto en Visual Studio. Esto permite que tu código acceda a las funciones y clases de la API de Revit.

## 2. **El archivo .dll**
Después de desarrollar tu complemento en Visual Studio, el siguiente paso es **compilar** el proyecto. Al compilarlo, Visual Studio convierte el código fuente que has escrito en un **archivo .dll** (Dynamic Link Library). Este archivo **.dll** contiene todo el código necesario para que Revit ejecute el complemento.

- **¿Qué es un archivo .dll?**: Es un archivo binario que almacena el código compilado de tu complemento, que Revit utilizará para ejecutar las funcionalidades que has desarrollado.
- **¿Dónde se genera el archivo .dll?**: Una vez que compilas el proyecto, el archivo .dll se encuentra en la carpeta **bin** dentro del directorio del proyecto:
 ```
     /MiProyecto/bin/Debug/MiComplemento.dll
```

## 3. **El archivo .addin**
Para que Revit pueda cargar y ejecutar el archivo **.dll** de tu complemento, es necesario crear un archivo **.addin**. Este archivo es un **archivo de configuración XML** que le dice a Revit dónde encontrar el archivo **.dll** y cómo debe cargarlo.

- **¿Qué es un archivo .addin?**: Un archivo .addin es un archivo de configuración en formato XML que indica a Revit la ruta del archivo .dll y la clase que debe ejecutar. Este archivo le permite a Revit reconocer y cargar el complemento al iniciar.
- **¿En qué lenguaje está escrito?**: El archivo .addin está escrito en **XML** (eXtensible Markup Language), un formato estándar para la configuración de datos estructurados.

### Ejemplo básico de un archivo .addin Type = Command:
```xml
<RevitAddIns>
<AddIn Type="Command">
  <Name>MiComplemento</Name>
  <Assembly>MiComplemento.dll</Assembly>
  <AddInId>12345678-ABCD-1234-ABCD-1234567890AB</AddInId>
  <FullClassName>MiNamespace.MyCommand</FullClassName>
  <VendorId>MiEmpresa</VendorId>
  <VendorDescription>Descripción del complemento</VendorDescription>
</AddIn>
</RevitAddIns>
```
### Ejemplo básico de un archivo .addin Type = Application:
```xml
<RevitAddIns>
    <AddIn Type="Application">
        <Name>MiComplemento</Name>
        <Assembly>MiComplemento.dll</Assembly>
        <AddInId>F3D88B86-6926-4328-8332-1DFB8B04B9A9</AddInId>
        <FullClassName>BIMCOPA.Application</FullClassName>
        <VendorId>Development</VendorId>
        <VendorDescription></VendorDescription>
        <VendorEmail></VendorEmail>
    </AddIn>
</RevitAddIns>
```
## ¿Qué contiene este archivo .addin?
- **Assembly:** Es la ruta donde se encuentra el archivo .dll generado por Visual Studio. Revit lo utiliza para cargar el complemento.
- **FullClassName** Especifica la clase dentro del archivo .dll que implementa el complemento.
- **AddinID** Es un identificador único para el complemento.
- **Type:** Define si el complemento es un Command (comando que se ejecuta manualmente) o una Application (aplicación que se ejecuta al iniciar Revit).
## Ubicación del archivo .addin:
El archivo .addin debe colocarse en una de las carpetas específicas donde Revit busca complementos al iniciar. Las ubicaciones típicas son:
- Carpeta de instalación de Revit (para complementos locales)
 ```
     C:\ProgramData\Autodesk\Revit\Addins\2023
```
Carpeta de usuario (para complementos específicos del usuario)
 ```
     C:\Users\TuUsuario\AppData\Roaming\Autodesk\Revit\Addins\2021\
```
## 4. ¿Cómo se complementan el archivo .dll y el archivo .addin?
- El archivo .dll contiene el código compilado de tu complemento, es decir, las instrucciones que Revit ejecutará.
- El archivo .addin le indica a Revit dónde está ubicado ese archivo .dll y cómo debe cargarlo.
Ambos archivos son necesarios para que Revit pueda reconocer, cargar y ejecutar el complemento
- El archivo .dll contiene la funcionalidad, mientras que el archivo .addin proporciona la configuración para cargar dicha funcionalidad en Revit.
              
## 5 Diagrama de todo este sistema.

![Imagen](https://github.com/Gaag13/CURSO_REVIT_API_BASICO/blob/main/IMAGENES/PEFIL%20DEL%20DESARROLLADOR%20BIM.png?raw=true)