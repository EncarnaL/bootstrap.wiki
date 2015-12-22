```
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

css

.carousel-caption{
					z-index: 10;
				}
				.carousel-inner > .item > img {
					position: absolute;
					top: 50px;
					left: 0px;
					min-width: 100%;
					height: auto;
				}
				.carousel-inner > .item {
					height: 500px;
				}

				@media(min-width: 768px){
					.carousel-inner > .item{
						height: 700px;
					}
				}
				.padded{
					padding: 100px 15px;




javascripts

<script>
	$(function(){
		$('.carousel').carousel({
			interval: 2000
		})
	})
</script>


```