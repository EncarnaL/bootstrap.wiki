```html
<!DOCTYPE html>
<html lang="es">
<head>
  <title>Index</title>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link href='https://fonts.googleapis.com/css?family=Lato:400,300' rel='stylesheet' type='text/css'>
  <link href='https://fonts.googleapis.com/css?family=Abel' rel='stylesheet' type='text/css'>
  <link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>
  <script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/js/bootstrap.min.js"></script>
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
<!-- Carrusel: Inicio -->
<div id="myCarousel" class="carousel slide">
	<ol class="carousel-indicators">
		<li data-target="#myCarousel" data-slide-to="0" class="active"></li>
		<li data-target="#myCarousel" data-slide-to="1"></li>
		<li data-target="#myCarousel" data-slide-to="2"></li>
	</ol>
	<div class="carousel-inner">
		<div class="item active">
			<img src="./assets/img/slide1.jpg" alt="">
			<div class="container active">
				<div class="carousel-caption">
					<h1>MUÉVEME</h1>
					<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Maiores natus, suscipit quos voluptates et neque facilis adipisci dignissimos odit, exercitationem consectetur ipsa veritatis enim eveniet eius numquam dolore repellat! Quidem.</p>
					<p><a href="" class="btn btn-primary btn-large">entra hoy</a></p>	
				</div>
			</div>
		</div>
		<div class="item">
			<img src="./assets/img/slide2.jpg" alt="">
			<div class="container active">
				<div class="carousel-caption">
					<h1>MUÉVEME</h1>
					<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Maiores natus, suscipit quos voluptates et neque facilis adipisci dignissimos odit, exercitationem consectetur ipsa veritatis enim eveniet eius numquam dolore repellat! Quidem.</p>
					<p><a href="" class="btn btn-primary btn-large">entra hoy</a></p>	
				</div>
			</div>
		</div>
		<div class="item">
			<img src="./assets/img/slide3.jpg" alt="">
			<div class="container active">
				<div class="carousel-caption">
					<h1>MUÉVEME</h1>
					<p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Maiores natus, suscipit quos voluptates et neque facilis adipisci dignissimos odit, exercitationem consectetur ipsa veritatis enim eveniet eius numquam dolore repellat! Quidem.</p>
					<p><a href="" class="btn btn-primary btn-large">entra hoy</a></p>	
				</div>
			</div>
		</div>
	</div>

<!-- Navegacion carrusel: Inicio -->
<a class="left carousel-control" href="#myCarousel" data-slide='prev'><span class="glyphicon glyphicon-chevron-left"></span></a>
<a class="right carousel-control" href="#myCarousel" data-slide='next'><span class="glyphicon glyphicon-chevron-right"></span></a>
<!-- Navegacion carrusel: Fin-->


<!-- Carrusel: Fin -->

</div>

<!-- Intro: Incio -->
<div id="intro">
	<div class="container">
		<div class="row">
			<div class="col-xs-3">
				<img class="img-responsive tpad" src="./assets/img/moveMe.png">
			</div>		

			<div class="col-xs-9">

				<h1>Muevete <span class="texto-claro">tu compañia</span></h1>	
				<p class="lead">Es un hecho establecido hace demasiado tiempo que un lector se distraerá con el contenido del texto de un sitio mientras que mira su diseño. El punto de usar Lorem Ipsum es que tiene una distribución más o menos normal de las letras, al contrario de usar textos como por ejemplo "Contenido aquí.". </p>
			</div>		
		</div>
	</div>
</div> 
<!-- Intro: Fin -->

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
						<span class="glyphicon glyphicon-asterisk"></span>
						<span class="glyphicon glyphicon-asterisk"></span>
						<span class="glyphicon glyphicon-asterisk"></span>
						<span class="glyphicon glyphicon-asterisk"></span>
						<span class="glyphicon glyphicon-euro"></span>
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

<script>
	$(function(){
		$('.carousel').carousel({
			interval: 1000
		})
	})
</script>
</body>
</html>
```