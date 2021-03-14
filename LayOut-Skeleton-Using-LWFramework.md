<!DOCTYPE html>
<html lang="en">
	<head>

		<title>{{App()->siteName . (isset($title) ? ' - '.$title : ''); }}</title>
		<meta name="keywords" content="{{ App()->keywords }}">
		<link rel="shortcut icon" href="{{ (isset($icon)) ? $icon: App()->siteIcon; }}">
		
		<meta charset="UTF-8" />
		<meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
		<meta http-equiv="X-UA-Compatible" content="IE=edge">
		<meta name="viewport" content="width=device-width, initial-scale=1">
		<meta name="robots" content="all,follow">

		<!--facebook social Sharing MetaTags -->
		<meta property="og:site_name" content="{{App()->siteName;}}">
		<meta property="og:title" content="{{ (isset($slug)) ? $slug : App()->siteName; }}">
		<meta property="og:description" content="{{ (isset($siteDescription)) ? $siteDescription : App()->siteDescription;  }}">
		<meta property="og:image" content="{{ (isset($siteLogo)) ? $title: App()->siteLogo;  }}">
		<meta property="og:url" content="{{ (isset($_SERVER['HTTPS']) && $_SERVER['HTTPS'] === 'on') ? 'https' : 'http' . '://'.$_SERVER['HTTP_HOST'].$_SERVER['REQUEST_URI'] }}">

		<!-- twitter social sharing metatags -->
		<meta name="twitter:title" content="{{ (isset($slug)) ? $slug : App()->siteName; }}">
		<meta name="twitter:description" content="{{ (isset($siteDescription)) ? $siteDescription : App()->siteDescription;  }}">
		<meta name="twitter:image" content=" {{ (isset($siteLogo)) ? $siteLogo: App()->siteLogo;  }}">
		<meta name="twitter:card" content="{{ (isset($siteLogo)) ? $siteLogo: App()->siteLogo;  }}">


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