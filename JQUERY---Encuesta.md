En la página ---> Editar Página --- Agregar Elemento Web --- Medios y Contenido --- Editor de contenido ---> Editar
en "Para crear un vínculo a un archivo de texto, escriba una dirección URL."
colocar:      /Sites/coco/Style Library/xxxx/encuestaVideos/videos.txt



`<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.1.0/jquery.min.js"></script>`

`<script>`
`$( document ).ready(function() {`
	
	`var obligatorio = "<br>(<span style="color:red">*</span>) Campos Obligatorios<br><br>";`
	`var bienvenida = "<p>Su opini&oacute;n es muy importante para nosotros, por lo que agradecemos su colaboraci&oacute;n para el diligenciamiento de la siguiente encuesta. La cual evaluará el conocimiento de MECI en la Agencia y su percepci&oacute;n frente a los servicios ofrecidos por el Grupo de Control Interno de Gesti&oacute;n.  </p>";`
	`var inicial = "Apreciado(a) Funcionario(a):<br>" +  bienvenida   + obligatorio + "<br><br>" + "<h1><b>INFORMACIÓN GENERAL</b></h1><br>";`

	`$(".ms-formtable>tbody>tr:nth-child(1) td").prepend("<iframe width="854" height="480" src="https://www.youtube.com/embed/9lldwvzMrWA" frameborder="0" gesture="media" allow="encrypted-media" allowfullscreen></iframe><br> ");	`
	`$(".ms-formtable>tbody>tr:nth-child(1) td").prepend("<h2><b>Planeación estrategia gestión del conocimiento</b></h2><br><br>");`
	
	`$(".ms-formtable>tbody>tr:nth-child(7) td").prepend("<iframe width="854" height="480" src="https://www.youtube.com/embed/szjznLbO1g0" frameborder="0" gesture="media" allow="encrypted-media" allowfullscreen></iframe><br>");`
	`$(".ms-formtable>tbody>tr:nth-child(7) td").prepend("<h2><b>Sucre Famiemprendo</b></h2><br>");`

	`$(".ms-formtable>tbody>tr:nth-child(13) td").prepend("<iframe width="854" height="480" src="https://www.youtube.com/embed/ovfMEPvNAi4" frameborder="0" gesture="media" allow="encrypted-media" allowfullscreen></iframe><br>");`
	`$(".ms-formtable>tbody>tr:nth-child(13) td").prepend("<h2><b>Cundinamarca Boyacá Contar para vivir</b></h2><br>");`
	
	`$(".ms-formtable>tbody>tr:nth-child(19) td").prepend("<iframe width="854" height="480" src="https://www.youtube.com/embed/Q_2N7oJDd34" frameborder="0" gesture="media" allow="encrypted-media" allowfullscreen></iframe><br>");`
	`$(".ms-formtable>tbody>tr:nth-child(19) td").prepend("<h2><b>Córdoba Curso de actualización docente<br>Herramientas para la construcción de paz</b></h2><br>");`
	
	`$(".ms-formtable>tbody>tr:nth-child(25) td").prepend("<iframe width="854" height="480" src="https://www.youtube.com/embed/4VcM1d4BXbU" frameborder="0" gesture="media" allow="encrypted-media" allowfullscreen></iframe><br>");`
	`$(".ms-formtable>tbody>tr:nth-child(25) td").prepend("<h2><b>Cesar Guajira Procesos didáctivos para la<br>salud mental un power para la reintegración</b></h2><br>");`
	
	`$(".ms-formtable>tbody>tr:nth-child(31) td").prepend("<iframe width="854" height="480" src="https://www.youtube.com/embed/2iVStYvOEXc" frameborder="0" gesture="media" allow="encrypted-media" allowfullscreen></iframe><br>");`
	`$(".ms-formtable>tbody>tr:nth-child(31) td").prepend("<h2><b>Caquetá Ruta familiar</b></h2><br>");`
	
	`$(".ms-formtable>tbody>tr:nth-child(37) td").prepend("<iframe width="854" height="480" src="https://www.youtube.com/embed/qkWuWK6DFo4" frameborder="0" gesture="media" allow="encrypted-media" allowfullscreen></iframe><br>");`
	`$(".ms-formtable>tbody>tr:nth-child(37) td").prepend("<h2><b>Bolívar Así PAZó 2017</b></h2><br>");`
	
	`$(".ms-formtable>tbody>tr:nth-child(43) td").prepend("<iframe width="854" height="480" src="https://www.youtube.com/embed/RDf3iI8bWpA" frameborder="0" gesture="media" allow="encrypted-media" allowfullscreen></iframe><br>");`
	`$(".ms-formtable>tbody>tr:nth-child(43) td").prepend("<h2><b>Bajo Magdalena Medio Ruta de fortalecimiento empresarial e inclusión laboral</b></h2><br>");`
	
	`$(".ms-formtable>tbody>tr:nth-child(49) td").prepend("<iframe width="854" height="480" src="https://www.youtube.com/embed/jeJiBEjCZWs" frameborder="0" gesture="media" allow="encrypted-media" allowfullscreen></iframe><br>");`
	`$(".ms-formtable>tbody>tr:nth-child(49) td").prepend("<h2><b>Atlántico Ceempar</b></h2><br>");`
	
	`$(".ms-formtable>tbody>tr:nth-child(55) td").prepend("<iframe width="854" height="480" src="https://www.youtube.com/embed/3V8V6zHGNbc" frameborder="0" gesture="media" allow="encrypted-media" allowfullscreen></iframe><br>");`
	`$(".ms-formtable>tbody>tr:nth-child(55) td").prepend("<h2><b>Alto Magdalena Medio Semillero juvenil para la paz y `la convivencia</b></h2><br>");`
`});`
`</script>`

