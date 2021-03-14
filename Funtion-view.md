`function view($file, $data)`
`{`
	`$viewPath = 'path/To/ViewFiles/'; `
	`$layoutPath ='path/to/layout/';`
	`$cachePath = 'path/to/cacche/';`
	`$template = new \CMGDevs_PureTemplate\Pure($viewPath, $layoutPath, $cachePath);`
	`return $template->view($file, $data);`
`}`



You can use thi function to render template in **app/Views/**