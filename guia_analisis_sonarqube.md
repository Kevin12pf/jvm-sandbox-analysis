# Guía: Clonación y Análisis de Calidad con SonarQube

Esta guía detalla los pasos seguidos para configurar el entorno y analizar el proyecto **jvm-sandbox** desde cero en Windows.

---

## 1. Clonación del Proyecto
Primero, clonamos el repositorio oficial de Alibaba en la carpeta de trabajo:
```powershell
# Ubicación: C:\Users\kevin\EyC
git clone https://github.com/alibaba/jvm-sandbox codigo_v1.0
```

## 2. Instalación de Herramientas Necesarias

### A. Apache Maven (Gestor de Proyectos)
Maven es necesario para compilar el código Java y generar los binarios que SonarQube analizará.
1. Se descargó el ZIP de Maven 3.9.15.
2. Se extrajo en `C:\Users\kevin\maven`.
3. Se añadió `C:\Users\kevin\maven\bin` a las variables de entorno (**PATH**).

### B. SonarScanner CLI (Analizador)
Es la herramienta que "lee" el código y envía los datos al servidor SonarQube.
1. Se descargó el ZIP de SonarScanner 6.1.0.
2. Se extrajo en `C:\Users\kevin\sonar-scanner`.
3. Se añadió `C:\Users\kevin\sonar-scanner\bin` al **PATH**.

### C. JDK 8 (Requisito de jvm-sandbox)
El proyecto usa librerías antiguas (`tools.jar`) que ya no existen en Java 11 o superiores.
- Se instaló mediante **winget**:
  ```powershell
  winget install AdoptOpenJDK.OpenJDK.8
  ```
- Ubicación: `C:\Program Files\AdoptOpenJDK\jdk-8.0.292.10-hotspot`

---

## 3. Preparación para el Análisis

### Paso 1: Compilación del Código
SonarQube requiere los archivos `.class` (binarios) para analizar correctamente la calidad del código Java. Debemos compilar usando el JDK 8 instalado:
```powershell
# Dentro de C:\Users\kevin\EyC\codigo_v1.0
$env:JAVA_HOME = "C:\Program Files\AdoptOpenJDK\jdk-8.0.292.10-hotspot"
$env:PATH = "$env:JAVA_HOME\bin;$env:PATH"
mvn clean compile -DskipTests
```

### Paso 2: Configuración de SonarScanner
El archivo `sonar-project.properties` debe estar en la raíz del proyecto (`codigo_v1.0`).
Asegúrate de tener esta línea clave para que el scanner encuentre los archivos compilados:
```properties
# Requisito para Java
sonar.java.binaries=**/target/classes
```

---

## 4. Ejecución del Análisis Final

Con el servidor de SonarQube corriendo (vía Docker), ejecutamos el scanner desde la carpeta del proyecto:

```powershell
# Dentro de C:\Users\kevin\EyC\codigo_v1.0
sonar-scanner
```

---

## 5. Verificación de Resultados
Una vez que veas el mensaje `EXECUTION SUCCESS`, puedes entrar al dashboard local:
🔗 [http://localhost:9000/dashboard?id=tg1-equipo3-jvm-sandbox](http://localhost:9000/dashboard?id=tg1-equipo3-jvm-sandbox)

> [!TIP]
> Si abres una nueva terminal, recuerda que ya tienes `mvn` y `sonar-scanner` disponibles globalmente, pero para compilar este proyecto específico siempre asegúrate de usar JDK 8.
