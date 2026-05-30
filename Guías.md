# Guías

## Configurar el proyecto

1. Clonar el repositorio:

git clone https://github.com/matsukiender-star/consultorio-clinico-java.git

2. Abrir el proyecto en IntelliJ IDEA
3. Verificar que JDK 11 esté configurado como SDK

## Ejecutar el programa

### Desde IntelliJ
1. Abrir la clase Main.java
2. Clic en el botón ▶ (Play) o Shift+F10

### Desde terminal
Abrir java -jar consultorio-clinico-java.jar

### Credenciales por defecto
- Usuario: admin
- Contraseña: admin123

## Crear un JAR ejecutable

1. En IntelliJ ir a File → Project Structure → Artifacts
2. Clic en + → JAR → From modules with dependencies
3. Seleccionar Main como clase principal
4. Clic en OK
5. Ir a Build → Build Artifacts → Build
6. El JAR se genera en out/artifacts/