```
<!DOCTYPE html>
<html lang="es">
<head>
	<title>Contacto</title>
	<meta charset="utf-8">
	<meta name="viewport" content="width=device-width, initial-scale=1">
	<link href='https://fonts.googleapis.com/css?family=Lato:400,300' rel='stylesheet' type='text/css'>
	<link href='https://fonts.googleapis.com/css?family=Abel' rel='stylesheet' type='text/css'>
	<link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css">
	
	<script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js">
	</script>
	
	<script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/js/bootstrap.min.js">
	</script>
	
	<link rel="stylesheet" href="./assets/style/bootstrap.css">
	<link rel="stylesheet" href="./assets/style/estilo.css">
</head>

<body>

<!-- Navegación: Inicio -->
<nav class="navbar navbar-default navbar-fixed-top" role="navigation">
	<div class="navbar-header"> 
			<button type="button" class="navbar-toggle" data-toggle="collapse" data-target=".navbar-collapse">
				<span class="sr-only"></span>
				<span class="icon-bar"></span>
				<span class="icon-bar"></span>
				<span class="icon-bar"></span>
			</button>
		<a class="navbar-brand" href="index.html">mi logo</a>
	</div>
	<div class="navbar-collapse collapse">
		<ul class="nav navbar-nav">
			<li> <a href="index.html">Inicio</a></li>
			<li> <a href="blog.html">Blog</a></li>
			<li> <a href="clientes.html">Clientes</a></li>
			<li class="active"> <a href="contacto.html">Contacto</a></li>
			<li class="dropdown">
			<a href="#" class="dropdown-toggle" data-toggle="dropdown"> Redes Sociales
			<b class="caret"></b></a>
				<ul class="dropdown-menu">
					<li> <a href="http://facebook.com">Facebook</a></li>
					<li> <a href="http://www.google.com">Google</a></li>
					<li> <a href="http://twitter.com">Twitter</a></li>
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
				<img class="img-responsive tpad" src="./assets/img/moveMe.png">
			</div>		

			<div class="col-xs-9">
				<h1>Contacto</h1>	
			</div>		
		</div>
	</div>
</div> 
<!-- Intro: Fin -->

<div class="map">
	<iframe src="https://www.google.com/maps/embed?pb=!1m14!1m12!1m3!1d1539.906024407474!2d-0.41709189071397623!3d39.47357458018602!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!5e0!3m2!1ses!2ses!4v1450885327010" width="100%" height="100%" frameborder="0" style="border:0" allowfullscreen></iframe>

</div>
<!-- Contenido: Inicio -->

<div class="container padded">
	<div class="rom">
		<div class="col-sm-8">
			<h2>Contacta</h2>
			<hr>
			<p>cualquier cosa que quieras saber</p>
			<form class="form horizontal" role="form">
				<div class="form-group">
					<label for="email" class="col-lg-2 contro-label">Email</label>
					<div class="col-lg-10">
						<input type="email" class="form-control" id="email" placeholder="Email">
						<br>
					</div>
				</div>

				<div class="form-group">
					<label for="mensaje" class="col-lg-2 contro-label">mensaje</label>
					<div class="col-lg-10">
						<textarea class="form-control" id="mensaje"	placeholder="mensaje" rows="6"></textarea>
						<br>
					</div>
				</div>

				<div class="form-group">
					<div class="col-lg-offset-2 col-lg-10">
						<a href="#modal-id" data-toggle="modal" class="btn btn-default btn-lg">Enviar</a>
					</div>
					<br>
				</div>
			</form>
		</div>

<div class="modal fade" id="modal-id">
	<div class="modal-dialog">
		<div class="modal-content">
			<div class="modal-header">
				<button type="button" class="close" data-dismiss="modal" aria-hidden="true">&times;</button>
				<h4 class="modal-title">Modal title</h4>
			</div>
			<div class="modal-body">
				
			</div>
			<div class="modal-footer">
				<button type="button" class="btn btn-default" data-dismiss="modal">Cerrar</button>
				<a href="index.html" class="btn btn-default">Enviar</a>
				
			</div>
		</div>
	</div>
</div>

		<div class="col-sm-4">
		<img src="./assets/img/office.jpg" class="img-responsive img-circle" alt="">
		<hr>
		<address>
						<h3>Tame</h3> 
						<span class="glyphicon glyphicon-map-marker"aria-hidden="true">
						Gregorio Gea, 61 <br>
						&nbsp;&nbsp;Mislata <br>
						<a href="mailto: tame@formacion.com"><span class="glyphicon glyphicon-envelope" aria-hidden="true"></span> tame@formacion.com</a><br>
						<a href="Tel: 96 3597244"> <span class="glyphicon glyphicon-phone-alt" aria-hidden="true"> </span> 96 3597244</a><br>
					</address>

		</div>
	</div>
</div>


	

<!-- Contenido: Fin -->

<!-- marketing: Inicio -->
<div class="marketing">
	<div class="container">
		<div class="row">
				<div class="col-sm-6">
					<img class="img-responsive tpad"src="./assets/img/app.png" alt="">
				</div>
			<div class="col-sm-6">
				<h3>SIEMPRE A MANO</h3><hr>
				<p>Generador de lorem ipsum. Descarga el loremipsum. Caracteres para relleno de texto para tus diseños y bocetos, libros, temas, templates.
				</p>
				<a href="#" class="btn btn-md btn-primary">Quédatelo</a>
			</div>	
		</div>
	</div>
</div>
<!-- marketing: Fin -->

<!-- Panel info: Inicio -->
<div class="info">
	<div class="container">
		<div class="row">
<!-- bien -->
			<div class="col-sm-8 tabbable">
				<ul class="nav nav-tabs">
					<li class="active"> <a href="#android" data toggle="tab">Android</a></li>
					<li> <a href="#bb" data toggle="tab">Blackberry</a></li>
					<li> <a href="#ios" data toggle="tab">iOs</a></li>
					<li> <a href="#win" data toggle="tab">Windows</a></li>
				</ul>
		

				<div class="tab-content">				
					<div class="tab-pane fade in active" id="androind"><p>Androind<br>
						<span class="glyphicon glyphicon-star"></span>
						<span class="glyphicon glyphicon-star"></span>
						<span class="glyphicon glyphicon-star"></span>
						<span class="glyphicon glyphicon-star"></span>
						<span class="glyphicon glyphicon-star-empty"></span>
						<span-hidden="true"></span></p>
					</div>	
				</div>	
					<div class="tab-pane fade in" id="bb">
					<p>Blackberry <img class="img-responsive" src="./assets/img/Logo blackberry.png" widt="150" class="pull-right"alt=""></p>
					</div>	
					<div class="tab-pane fade in" id="ios"><p>IOS</p></div>
                	<div class="tab-pane fade in" id="win"><p>Windows</p></div>
				
			</div> 
			

<!-- bien -->	
			<div class="col-sm-3 col-sm-offset-1">  
				<blockquote>
				<p> Lorem ipsum dolor sit amet, consectetuer adipiscing elit, sed diam nonummy nibh euismod tincidunt ut laoreet dolore magna aliquam erat volutpat. Ut wisi enim ad minim veniam.</p>
				<small>Kenny Jee, <cite>megusta</cite></small>
				</blockquote>
			</div> 
			
<!-- bien -->		
<!-- biennnnnnnnnnnnnnn -->


		</div>
	</div>
</div>
<!-- Panel info: Fin -->
<div class="ftr">
	<div class="container">
		<div class="row">
			<footer>
				<div class="pull-left ft_space">
					<address>
						<h3>Tame</h3> 
						<span class="glyphicon glyphicon-map-marker"aria-hidden="true">
						Gregorio Gea, 61 <br>
						&nbsp;&nbsp;Mislata <br>
						<a href="mailto: tame@formacion.com"><span class="glyphicon glyphicon-envelope" aria-hidden="true"></span> tame@formacion.com</a><br>
						<a href="Tel: 96 3597244"> <span class="glyphicon glyphicon-phone-alt" aria-hidden="true"> </span> 96 3597244</a><br>
					</address>
				</div>

				<div class="pull-right ft_space">
					<img src="./assets/img/moveMe.png" alt="" class="image-responsive">
					<p>&copy; Mi <b>copyright</b> 2015 casi 16</p>
				</div>
			</footer>
		</div>
	</div>
</div>

<!-- Intervalo para la fotos del Carrusel: Inicio -->

<!-- Intervalo para la fotos del Carrusel: Fin -->
</html>