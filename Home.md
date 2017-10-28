Welcome to the mycode wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>

<input id="value" type="text"><button id="change" onclick="change()">change</button> 
<p class="cur" hidden>current</p>
<p class="curreted" hidden>currented</p>
<p id="show"></p>
  <script>
    function change(){
	var values=document.getElementById("value");
	if(values="current"){
	var currents=document.getElementsByClassName("cur").value;
	document.getElementById("show").innerHTML=currents;
 }

}
  </script>
</body>

</html>