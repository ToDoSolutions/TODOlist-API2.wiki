<table style="width: 100%; text-align: center;">
    <tr>
        <td style="width: 33%;"><i><b>HTTP</b></i></td>
        <td style="width: 33%;"><i><b>URI</b></i></td>
        <td style="width: 33%;"><i><b>Description</b></i></td>
    </tr>
    <tr>
        <td style="width: 100%; padding-top: 50px;">GET</td>
        <td style="width: 100%; padding-top: 50px;">/tasks</td>
        <td style="width: 100%; padding-top: 50px;">Retorna todas las tareas que hay en la API.
            <ul>
                <li><b>order:</b> Ordena todas las tareas siguiendo el orden: título, estado, fecha de comienzo, fecha
                    de finalización, prioridad, dificultad y duración.
                </li>
                <li><b>limit:</b> Limita el número de las tareas que aparecerán tras una petición.
                </li>
                <li><b>offset:</b> Muestra todas las tareas a partir de un número determinado.
                </li>
                <li><b>fields:</b> Enseña de todas las tareas solamente los campos que se le especifique entre los
                    siguientes: título, descripción, anotación, estado, fecha de comienzo, fecha de finalización,
                    prioridad, dificultad y duración.
                </li>
                <li><b>title:</b> Muestra todas las tareas que coincidan con el título que se ponga.
                </li>
                <li><b>status:</b> Retorna todas las tareas que tengan el estado que se haya asignado entre los
                    siguientes: draft, in revision, in progress, cancelled, done.
                </li>
                <li><b>startDate:</b> Enseña todas las tareas que a partir del siguiente criterio.
                    <ol>
                        <li><b>></b>:Devuelve aquellas que posteriores a la fecha indicada.</li>
                        <li><b><</b>:Devuelve aquellas que sean anteriores a la fecha indicada.</li>
                        <li><b>=</b>:Devuelve aquellas que sean iguales a la fecha indicada.</li>
                    </ol>
                    Se pueden combinar hasta dos operaciones de las anteriores dadas.
                </li>
                <li><b>finishedDate:</b> Enseña todas las tareas a partir del siguiente criterio.
                    <ol>
                        <li><b>></b>:Devuelve aquellas que posteriores a la fecha indicada.</li>
                        <li><b><</b>:Devuelve aquellas que sean anteriores a la fecha indicada.</li>
                        <li><b>=</b>:Devuelve aquellas que sean iguales a la fecha indicada.</li>
                    </ol>
                    Se pueden combinar hasta dos operaciones de las anteriores dadas.
                </li>
                <li><b>priority:</b> Enseña todas las tareas que compartan la prioridad que se ponga.
                </li>
                <li><b>difficulty:</b> Enseña todas las tareas que compartan la dificultad que se ponga.
                </li>
                <li><b>duration:</b> Enseña todas las tareas a partir del siguiente criterio.
                    <ol>
                        <li><b>></b>:Devuelve aquellos que superen el número indicado.</li>
                        <li><b><</b>:Devuelve aquellos que sean inferiores al número indicado.</li>
                        <li><b>=</b>:Devuelve aquellos que sean iguales al número indicado.</li>
                    </ol>
                </li>
            </ul>
        </td>
    </tr>
    <tr>
        <td style="width: 100%; padding-top: 50px;">GET</td>
        <td style="width: 100%; padding-top: 50px;">/tasks/{taskId}</td>
        <td style="width: 100%; padding-top: 50px;">
            Devuelve la tarea cuya id coincida con la solicitada.
            <ul>
                <li><b>fields:</b> Enseña de la tarea solamente los campos que se le especifique entre los siguientes:
                    título, descripción, anotación, estado, fecha de comienzo, fecha de finalización, prioridad,
                    dificultad y duración.
                </li>
            </ul>
        </td>
    </tr>
    <tr>
        <td style="width: 100%; padding-top: 50px;">POST</td>
        <td style="width: 100%; padding-top: 50px;">/tasks</td>
        <td style="width: 100%; padding-top: 50px;">Añade una nueva tarea que se guardará en formato JSON junto con las
            tareas ya almacenadas. (No es necesario pasar la id)
        </td>
    </tr>
    <tr>
        <td style="width: 100%; padding-top: 50px;">PUT</td>
        <td style="width: 100%; padding-top: 50px;">/tasks</td>
        <td style="width: 100%; padding-top: 50px;">Actualiza los atributos de una tarea específica. (Se debe incluir la
            id de la tarea en JSON)
        </td>
    </tr>
    <tr>
        <td style="width: 100%; padding-top: 50px;">DELETE</td>
        <td style="width: 100%; padding-top: 50px;">/tasks/{taskId}</td>
        <td style="width: 100%; padding-top: 50px;">Elimina la tarea cuya id coincida con la solicitada.</td>
    </tr>
</table>