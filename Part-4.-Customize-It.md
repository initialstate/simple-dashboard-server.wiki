## Change the iframe embed
If you take a peek at the main HTML file in this example, [dashboard.html](https://github.com/initialstate/simple-dashboard-server/blob/master/dashboard.html), you will see the following:

``` html
<html>
	<head>
		<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1, user-scalable=0">
		<title>Weather Dashboard</title>
		<link rel="stylesheet" type="text/css" href="dashboard.css" />
	</head>
	<body>
		<img src="nashville.jpg">
		<div class="is-embed">
			<iframe src="https://iot.app.initialstate.com/embed/#/tiles/bkt_ebon1jp1i2kqc"></iframe>
		</div>
	</body>
</html>
```

Notice our iframe embed code on line 10. You can very easily replace this iframe embed code with your own. This will turn our example data dashboard into your personal, customized data dashboard. 

## Change the header image
Line 8 of [dashboard.html](https://github.com/initialstate/simple-dashboard-server/blob/master/dashboard.html) displays the header image. 

``` html
<img src="nashville.jpg">
```

This image is located in the public subdirectory of this example project. For example:

``` bash
$ ls /home/pi/simple-dashboard-server/public
dashboard.css  franklin.jpg  nashville.jpg
```

You can upload your own image to your Pi and change this line of HTML code accordingly. To upload an image to your Pi remotely, you can use SCP (secure copy). Follow the instructions at [https://www.raspberrypi.org/documentation/remote-access/ssh/scp.md](https://www.raspberrypi.org/documentation/remote-access/ssh/scp.md). 

[<< Part 3: Run It](Part-3.-Run-It)