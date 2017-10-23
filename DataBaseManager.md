
***
# Clase DataBaseManager:


***
Variables: String CONNECTION_STRING, String PASSWORD, String USERNAME (variables para la conexión a la BD)

***
Constructores: no tiene constructores ya que se trata de una clase estática.

***
Métodos:

**-Connection getConnection() throws SQLException**

(Devuelve una conexión a la BD)

**-ArrayList<String[]> getNombresEquipo() throws SQLException**

(Devuelve una lista de Strings con los nombres, apellidos, DNI y UO del equipo de desarrollo)

**-ArrayList<String[]> getAtletasSinPagar() throws SQLException**

(Devuelve una lista de Strings con los datos de los atletas que aún no han pagado. Formato: NOMBRE APELLIDOS, DNI, CARRERA, En plazo.)

**-ArrayList<String[]> getAtletasFueraPlazoPago() throws SQLException**

(Devuelve una lista de Strings con los datos de los atletas que están fuera del plazo de pago (48h). Formato:
DNI, FK_CARRERA.)

**-void actualizarPagado(String DNI, String carrera) throws SQLException**

(Cambia el estado del atleta (dni y nombre carrera) a pagado.)

**-List<String[]> getCorredores() throws SQLException**

(Devuelve una lista con todos los corredores de la BD. Formato: DNI, NOMBRE, APELLIDOS, SEXO, FECHA_NACIMIENTO, FK_CARRERA, FECHA_INSCRIPCION, ESTADO, TIEMPO, DORSAL)

**-ArrayList<String> getCarreras() throws SQLException**

(Devuelve una lista con los nombres de todas las carreras registradas en la BD)

**-ArrayList<String[]> getAtletas() throws SQLException (DUPLICADA)**

(Dvuelve una lista de Strings con los datos de los corredores en la BD. Formato: DNI, NOMBRE, APELLIDOS, FK_CARRERA, ESTADO)

**-boolean atletaEstaEnCarrera(String dniAtleta, String fk_carrera) throws SQLException**

(Comprueba si un atleta (DNI) está en una carrera dada (FK_CARRERA))

**-boolean añadirCiertoAtleta(Atleta atleta) throws SQLException**

(Añade un atleta a la BD. Dvuelve true si pudo completar la operación, y false en caso contrario)

**-void añadirTiempoAtleta(String carrera, String tiempo, String dni) throws SQLException**

(Para un atleta en una carrera, le añade el tiempo que tardó en finalizar la carrera. Si no tiene tiempo registrado, se introduce un "---")

**-ArrayList<String> getDNIs(String carrera) throws SQLException**

(Devuelve una lista de dnis de los atletas que participan en la carrera introducida por parámetro.)

**-ArrayList<String[]> listarAtletas(String fk_carrera) throws SQLException**

(Devuelve una lista de atletas según una carrera pasada como parámetro. Formato: DNI, NOMBRE, SEXO, FECHA_INSCRIPCION, ESTADO, DORSAL.)

**-boolean existeCarrera(String carrera) throws SQLException**

(Comprueba si la carrera introducida por parámetro existe en la BD.)

**-void actualizarDorsales(ArrayList<String[]> atletas, String carrera) throws SQLException**

(Añade dorsales a los atletas introducidos por parámetro para la carrera indicada. La lista atletas tiene el mismo formato que la devuelta por "listarAtletas".)

**-int getSiguienteDorsalDisponible(String carrera) throws SQLException**

(Devuelve el siguiente dorsal disponible en la carrera introducida por parámetro. Tienen preferencia los 10 primeros números, reservados para compromisos, pero en caso de estar ya ocupados, coge el siguiente que esté libre por arriba.)

**-void añadirDorsalCorredor(String dni, String carrera, String dorsal) throws SQLException**

(Asigna un dorsal a un corredor en una carrera.)

**-ArrayList<String[]> getAtletasSinPagarCarrera(String carrera) throws SQLException**

(Devuelve una lista de atletas que no han pagado para una carrera indicada por parámetro)

**String comprobarAtletaPagado(String dni, String carrera) throws SQLException**

(Devuelve el string pagado si el corredor de cierto dni en cierta carrera pasados por parametro ha pagado)

***
Descripción: clase para el manejo de la base de datos de la aplicación. 

