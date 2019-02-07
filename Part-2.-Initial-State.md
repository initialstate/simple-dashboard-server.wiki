![Initial State Dashboard](https://github.com/InitialState/simple-dashboard-server/wiki/img/initialstate_dashboard.jpg)

In this example, we have a live [Initial State](https://www.initialstate.com/?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Simple-Dashboard%20-%20%5BSU%5D) dashboard that we want to embed in our custom webpage. _([Initial State](https://www.initialstate.com/?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Simple-Dashboard%20-%20%5BSU%5D) is a data streaming + data visualization service that lets you create dashboards, waveforms, triggers, etc. from historical and real-time data.)_

If we simply wanted to share this dashboard as is, we could use its share URL: 

https://go.init.st/0hw08py _(learn more about sharing Initial State data [here](https://support.initialstate.com/hc/en-us/articles/360002893592-Sharing-a-Data-Bucket))_ 

We want to embed this dashboard into a custom webpage with other elements like an image, which is the entire point of this tutorial. Initial State lets you generate an iframe embed for any of your dashboards. iframe elements can be easily inserted into custom HTML, which allows us to build whatever we want around them. The iframe embed code for this dashboard looks like this:
``` html
<iframe src="https://iot.app.initialstate.com/embed/#/tiles/bkt_ebon1jp1i2kqc"></iframe>
```

We already have a complete Node.js example in this repo to play with that uses this iframe embed. Let's play.

## Clone the Node.js example repo
Run the following to clone the example Node.js project GitHub repo onto your Pi:

``` bash
$ git clone https://github.com/initialstate/simple-dashboard-server.git
```

Install the example project:

``` bash
$ cd simple-dashboard-server 
$ npm install 
```

We are ready to run our Node.js web server and view our hosted web page.

[<< Part 1: Node.js](Part-1.-Nodejs) - [Part 3: Run It >>](Part-3.-Run-It)