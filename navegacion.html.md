```html
<!DOCTYPE html>
<html lang="es">
<head>
  <title>Navegación</title>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>
  <script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/js/bootstrap.min.js"></script>
  <style type="text/css">
   html, body{
   		height: 1500px;
   		}
   		#intro{

   			background: url(purpalt.png) repeat;
   			padding: 100px 15px 60px;
   			color: #fff;
   			}
   			.texto-claro{
   				color: #bfafaf;
   				font-weight: 0.8em;
   			}
   			.tpad{
   				padding-top: 25px;
   			}
   		}
   		.cuerpo{
   			background: #BBFFFF;
   			width-left: 500px;
   			height:;200
   			}
  </style>
</head>
<body>
<!-- Navegación: Inicio -->
<nav class="navbar navbar-default navbar-fixed-top" role="navigation">
	<div class="navbar-header"> 
			<button type="button" class="navbar-toggle" data-toggle="collapse" data-target=".navbar-collapse">
				<span class="sr-only"> </span>
				<span class="icon-bar"> </span>
				<span class="icon-bar"> </span>
				<span class="icon-bar"> </span>
			</button>

			<a class="navbar-brand" href="index.html">mi logo</a>
	</div>
	<div class="navbar-collapse collapse">
		<ul class="nav navbar-nav">
			<li class="active"> <a href="index.html">Inicio</a></li>
			<li> <a href="blog.html">Blog</a></li>
			<li> <a href="clientes.html">Clientes</a></li>
			<li> <a href="contacto.html">Contacto</a></li>
			<li class="dropdown">
				<a href="#" class="dropdown-toggle" data-toggle="dropdown"> Redes Sociales<b class="caret"></b></a>
				<ul class="dropdown-menu">
					<li> <a href="http://facebook.com">Facebook</a></li>
					<li> <a href="http://www.google.com">Google</a></li>
					<li> <a href="http://twitter.com">Twitter</a></li>
				</ul>
			</li>
			<li class="dropdown">
				<a href="#" class="dropdown-toggle" data-toggle="dropdown">Bancos<b class="caret"></b></a>
				<ul class="dropdown-menu">
					<li> <a href="santander.htlm">Santander</a></li>
					<li> <a href="bbva.htlm">BBVA</a></li>
					<li> <a href="vizcaya.htlm">Vizcaya</a></li>
				</ul>
			</li>
		</ul>
	</div>
</nav>
<!-- Navegación: Fin -->

<!-- Intro: Incio -->
<div id="intro">
	<div class="container">
		<div class="row">
			<div class="col-xs-3">
				<img class="img-responsive tpad"  src="moveMe.png">

			</div>		
			<div class="col-xs-9">
				<h1>Muevete <span class="texto-claro">tu compañia</span></h1>	
				<p class"lead">Es un hecho establecido hace demasiado tiempo que un lector se distraerá con el contenido del texto de un sitio mientras que mira su diseño. El punto de usar Lorem Ipsum es que tiene una distribución más o menos normal de las letras, al contrario de usar textos como por ejemplo "Contenido aquí, contenido aquí". </p>
			</div>		
		</div>

	</div>
</div> 
<!-- Intro: Fin -->
 <!-- cuerpo inventado: inicio -->
	<div class="cuerpo">
		<div class="row">
			<div class="col-xs-12">
				<h1>Muevete <span class="texto-claro">tu compañia</span></h1>	
				<p class"lead">Es un hecho establecido hace demasiado tiempo que un lector se distraerá con el contenido del texto de un sitio mientras que mira su diseño. El punto de usar Lorem Ipsum es que tiene una distribución más o menos normal de las letras, al contrario de usar textos como por ejemplo "Contenido aquí, contenido aquí". </p>
			</div>
		</div>
	</div>

 <!-- cuerpo inventado: Fin -->
</body>

<!-- Pie de Página: Inicio -->

<footer>
	<div id="Piepagina">
	<div class="container">
		<div class="row">
			<div class="col-xs-4">
				<img class="img-responsive tpad"  src="">
			</div>		
			<div class="col-xs-4">
				<h1>Muevete <span class="texto-claro">tu compañia</span></h1>	
				<p class"lead">Es un hecho establecido hace demasiado tiempo que un lector se distraerá con el contenido del texto de un sitio mientras que mira su diseño. El punto de usar Lorem Ipsum es que tiene una distribución más o menos normal de las letras, al contrario de usar textos como por ejemplo "Contenido aquí, contenido aquí". </p>
			</div>	
			<div class="col-xs-4">
				<li class="dropdown">
					<a href="#" class="dropdown-toggle" data-toggle="dropdown"> Redes Sociales<b class="caret"></b></a>
					<ul class="dropdown-menu">
						<li> <a href="http://facebook.com">Facebook</a></li>
						<li> <a href="http://www.google.com">Google</a></li>
						<li> <a href="http://twitter.com">Twitter</a></li>
					</ul>
				</li>
			</div>		
		
		</div>

	</div>
</div> 

</footer>
<!-- Pie de Página: Fin -->

</html>
```