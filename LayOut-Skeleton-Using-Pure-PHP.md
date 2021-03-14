<!DOCTYPE html>
<html lang="en">
	<head>

		
		<meta name="keywords" content="">
		<link rel="shortcut icon" href="path/to/faveicon.ico">
		
		<meta charset="UTF-8" />
		<meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
		<meta http-equiv="X-UA-Compatible" content="IE=edge">
		<meta name="viewport" content="width=device-width, initial-scale=1">
		<meta name="robots" content="all,follow">

		{yield header}
		<!-- archivos css -->
		{yield css}
		<!-- archivos css/font -->
		{yield font}
	</head>
	<body>
		<!-- content-->
    	{yield body}

    	<!-- archivos css -->
		{yield js}
    </body>

	<footer>
		{yield footer}
	</footer>
</html>