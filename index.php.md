<form action="index.php" method="POST">
<article id="work" class="wrapper style2">
			<div class="container">
					<header>
						<h2>Калькулятор</h2>
						<p>звичайний калькулятор онлайн</p><br>
						<div method="POST" action="index.php">
						<input type="text" name="a">
						<input type="text" name="b">
<input type="submit" value="+" name="t">
<input type="submit" value="-" name="t">
<input type="submit" value="*" name="t">
<input type="submit" value="/" name="t">
</div>
					</header>
				</div>
			</article>
			</form>

<?php
$a=$_POST['a'];
$bb=$_POST['b'];
$t=$_POST['t'];

if ($t=="+") {
$c=$a+$b;
 echo $a."+".$b."=".$c;
}
else if($t=="-"){
$p=$a-$b;
 echo $a."-".$b."=".$p;
}
else if($t=="/"){
$w=$a/$b;
 echo $a."/".$b."=".$w;
 }
 else if($t=="*"){
$e=$a*$b;
 echo $a."*".$b."=".$e;
}
?>