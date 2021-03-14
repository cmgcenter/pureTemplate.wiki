#step 1: create a New function with 2 params and call siteMap($map, $type)
```php
siteMap($map, $type)
{
   $template = new \CMGDevs_PureTemplate\Pure($viewsPath, $LayoutPath, $cachePath);
   return $template->viewMap($map, $typeOfMap);
}
```
Change:
$viewsPath, $LayoutPath, $cachePath and Set your path/to especific folders.
Example:
$viewsPath = "yourproject/app/views/";
$LayoutPath= "yourproject/app/layout/";
$cachePath = "yourproject/app/cache/";

#step 2: in your controllers call function SiteMap($map, $type)
```php
$router->get('/sitemap/(.*)', function($type)
{
       //you must use a router like: (https://github.com/bramus/router)	
	$map = [
		['name'=>'cris', 'url'=>'cris.com'],
		['name'=>'jon', 'url'=>'jon.com']
	];

	siteMap($map, $type);
});
```

#map = array with all data you want to display
#type = name of data, likes: users, posts, stores, items, videos, photos....
