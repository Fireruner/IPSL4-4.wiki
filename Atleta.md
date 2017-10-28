***
# Clase Atleta:

***
Variables: String sexo, String nombre, String dni, String apellidos, String estado ( el estado de la inscripcion del atleta), String tiempo ( ), String fk_carrera,  String dorsal, String posicion,String categoria, LocalDate fechaDeNacimiento, LocalDate fecha_inscripcion.
***
Constructores:

**-Atleta(String dni, String nombre, String apellidos, String sexo, LocalDate fechaDeNacimiento,
			String fk_carrera, LocalDate fecha_inscripcion, String estado, String tiempo, String dorsal, String categoria)**

(recibe las fechas en tipo Local Date)

**-Atleta(String dni, String nombre, String apellidos, String sexo, String fechaDeNacimiento,
			String fk_carrera, String fecha_inscripcion, String estado, String tiempo, String dorsal, String categoria)**

(Recibe las fechas en tipo String)
***
Métodos:

**-void imprimirResguardo() throws IOException**

(Crea un fichero con los datos de la inscripcion. Nombre del fichero: "Resguardo 'dni' 'nombre carrera'.txt")
***
Descripción: Clase para el manejo de los datos de atletas.