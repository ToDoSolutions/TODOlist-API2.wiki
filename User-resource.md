<table style="width: 100%; text-align: center;">
    <tr>
        <td style="width: 33%;"><i><b>HTTP</b></i></td>
        <td style="width: 33%;"><i><b>URI</b></i></td>
        <td style="width: 33%;"><i><b>Description</b></i></td>
    </tr>
    <tr>
        <td style="width: 100%; padding-top: 50px;">GET</td>
        <td style="width: 100%; padding-top: 50px;">/users</td>
        <td style="width: 100%; padding-top: 50px;">Vista de todos los usuarios que hay en la API.
            <ul>
                <li><b>order:</b> Ordena todos los usuarios siguiendo el orden: título, estado, fecha de comienzo, fecha
                    de finalización, prioridad, dificultad y duración.
                </li>
                <li><b>limit:</b> Limita el número de los usuarios que aparecerán tras una petición.
                </li>
                <li><b>offset:</b> Muestra todas los usuarios a partir de un número determinado.
                </li>
                <li><b>fieldsUser:</b> Enseña de todos los usuarios solamente los campos que se le especifique entre los
                    siguientes: nombre, apellido, email, avatar, biografía, ubicación, tareas completadas.
                </li>
                <li><b>fieldsTask:</b> Enseña de todos los usuarios solamente los campos de las tareas que se le
                    especifique entre los siguientes: título, descripción, anotación, estado, fecha de comienzo, fecha
                    de finalización, prioridad, dificultad y duración.
                </li>
                <li><b>name:</b> Muestra todos los usuarios que coincidan con el nombre que se ponga.
                </li>
                <li><b>surname:</b> Muestra todos los usuarios que coincidan con el apellido que se ponga.
                </li>
                <li><b>email:</b> Enseña todos los usuarios que coincidan con el email que se ponga.
                </li>
                <li><b>location:</b> Enseña todos los usuarios que compartan la ubicación que se ponga.
                </li>
                <li><b>taskCompleted:</b> Realiza las siguientes funciones:
                    <ol>
                        <li><b>></b>:Devuelve aquellos que superen el número indicado.</li>
                        <li><b><</b>:Devuelve aquellos que sean inferiores al número indicado.</li>
                        <li><b>=</b>:Devuelve aquellos que sean iguales al número indicado.</li>
                    </ol>
                    Se pueden combinar hasta dos operaciones de las anteriores dadas.
                </li>
            </ul>
        </td>
    </tr>
    <tr>
        <td style="width: 100%; padding-top: 50px;">GET</td>
        <td style="width: 100%; padding-top: 50px;">/users/{userId}</td>
        <td style="width: 100%; padding-top: 50px;">Muestra el usuario cuya id coincida con la solicitada.
            <ul>
                <li><b>fieldsUser:</b> Enseña de un usuario solamente los campos que se le especifique entre los
                    siguientes: nombre, apellido, email, avatar, biografía, ubicación, tareas completadas.
                </li>
                <li><b>fieldsTask:</b> Enseña de un usuario solamente los campos de las tareas que se le especifique
                    entre los siguientes: título, descripción, anotación, estado, fecha de comienzo, fecha de
                    finalización, prioridad, dificultad y duración.
                </li>
            </ul>
        </td>
    </tr>
    <tr>
        <td style="width: 100%; padding-top: 50px;">POST</td>
        <td style="width: 100%; padding-top: 50px;">/users</td>
        <td style="width: 100%; padding-top: 50px;">Almacena un nuevo usuario que se guardará en formato JSON junto con
            los usuarios ya añadidos. (No es necesario poner la id)
        </td>
    </tr>
    <tr>
        <td style="width: 100%; padding-top: 50px;">POST</td>
        <td style="width: 100%; padding-top: 50px;">/users/{userId}/{taskId}</td>
        <td style="width: 100%; padding-top: 50px;">Asigna a un usuario del sistema una tarea específica que no tenía
            pendiente.
        </td>
    </tr>
    <tr>
        <td style="width: 100%; padding-top: 50px;">PUT</td>
        <td style="width: 100%; padding-top: 50px;">/users</td>
        <td style="width: 100%; padding-top: 50px;">Actualiza los atributos de un usuario específico. (Se debe incluir
            la id del usuario en JSON)
        </td>
    </tr>
    <tr>
        <td style="width: 100%; padding-top: 50px;">DELETE</td>
        <td style="width: 100%; padding-top: 50px;">/users/{userId}</td>
        <td style="width: 100%; padding-top: 50px;">Elimina el usuario cuya id coincida con la solicitada.</td>
    </tr>
    <tr>
        <td style="width: 100%; padding-top: 50px;">DELETE</td>
        <td style="width: 100%; padding-top: 50px;">/users/{userId}/{taskId}</td>
        <td style="width: 100%; padding-top: 50px;">Borra una tarea indicada por su id para un usuario determinado.</td>
    </tr>
</table>