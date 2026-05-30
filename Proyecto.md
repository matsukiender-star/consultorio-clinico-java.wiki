# Proyecto

## Diagrama de Flujo

![Diagrama de Flujo](https://raw.githubusercontent.com/matsukiender-star/consultorio-clinico-java/main/diagrama_flujo.png)

## Clases del sistema

### Main
Clase principal. Contiene el sistema de login y el menú interactivo con 7 opciones. Coordina todas las operaciones del sistema.

### Doctor
Representa un médico del consultorio.
- **Atributos:** id, nombreCompleto, especialidad
- **Métodos:** toCSV(), fromCSV(), registrar(), obtenerTodos(), buscarPorId(), mostrarInfo()

### Paciente
Representa un paciente del consultorio.
- **Atributos:** id, nombreCompleto
- **Métodos:** toCSV(), fromCSV(), registrar(), obtenerTodos(), buscarPorId(), mostrarInfo()

### Cita
Representa una cita médica que relaciona un doctor con un paciente.
- **Atributos:** id, fechaHora, motivo, idDoctor, idPaciente
- **Métodos:** toCSV(), fromCSV(), registrar(), obtenerTodas(), mostrarInfo()

### Administrador
Gestiona el control de acceso al sistema.
- **Atributos:** usuario, contrasena
- **Métodos:** toCSV(), validarCredenciales(), crearAdminPorDefecto()

### GestorArchivos
Clase utilitaria para operaciones con archivos CSV.
- **Métodos:** verificarCarpeta(), verificarArchivo(), leerArchivo(), escribirArchivo(), agregarLinea()