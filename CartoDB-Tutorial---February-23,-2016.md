### http://bit.ly/DCCarto

## Terms/Tools:

* [CartoDB](https://cartodb.com/):
	*  is a Software as a Service (SaaS) cloud computing platform that provides GIS and web mapping tools for display in a web browser. CartoDB users can use the company's free platform or deploy their own instance of the open source software. CartoDB is offered as freemium service, where accounts are free up to a certain size. For larger accounts, a fee is applied. Src: [wikipedia](https://en.wikipedia.org/wiki/CartoDB)
* [geojson](https://en.wikipedia.org/wiki/GeoJSON):
	* is an open standard format designed for representing simple geographical features, along with their non-spatial attributes, based on JavaScript Object Notation. src:[wikipedia](https://en.wikipedia.org/wiki/GeoJSON)
	* interactively make a geojson file with [geojson.io](http://geojson.io/).
* [Github](https://github.com/)
	* Github is awesome - it is a social coding platform for sharing software, building on it, and documenting and version controlling software. If you're reading, this, you're probably reading it from Github.


***
## Getting Started:

### Sign-up for CartoDB:
* Sign up for CartoDB by going to [Cartodb.com](https://cartodb.com/)
	* you can login with your [google account](https://www.google.ca/) or 
	* select a **username**, **email**, and **password**

### Create a new map!
If you've just created your account, you'll get a nice prompt like this:

![](https://github.com/maptime/dc/blob/gh-pages/img/newmap2.png)

Or if you already had an account you'll be taken to your dashboard. Let's explore the Editor a bit

## Exploring the Editor:

There are two basic views when working in the CartoDB Editor, Your Maps & Your Datasets

### Your Maps
Here is where you'll find previous maps you've worked on and where you can create new maps
![](https://github.com/maptime/dc/blob/gh-pages/img/yourmaps.png)

### Your Datasets
Here is where you'll get a list of the datasets you have in your account as well as options to connect to public datasets from the Data Library
![](https://github.com/maptime/dc/blob/gh-pages/img/yourdatasets.png)

### Connect dataset:
Let's start exploring CartoDB by clicking on New Dataset to gather data for our map!

![](https://github.com/maptime/dc/blob/gh-pages/img/newdataset.png)

## Gathering Data

There are a few ways we can add data to CartoDB. First, lets find some data on [opendata.dc.gov](DC's Open Data site) and connect it to CartoDB. 

1. Head to http://opendata.dc.gov/ and search for Vision Zero. Vision Zero is a nation-wide initiative that aims to reduce all traffic-related deaths down to zero. DC has put together a web app where citizens contributed perceived dangers on the street to a map - this is the crowdsourced data from that map. 
2. Click on the first result. 
3. Click over to the table tab and zoom in if you want to check out the data we're working with. 
4. Click on API. This dataset's API is a way for us to pull the data out of the server where the dataset lives. 
5. Click on GeoJSON and copy the link to your computer. 
![](https://github.com/maptime/dc/blob/gh-pages/img/geojson.png)

Now we have the dataset ready to connect in CartoDB! Moving to CartoDB...

6. Head to your datasets and click `New Dataset`.
7. In the lower right text field, paste the Vision Zero GeoJSON link and hit `Submit`. 
8. Click `Connect Dataset` at the bottom of the screen. You might have to do this a few times -- for some reason it fails inexplicably. 

And presto! We should be seeing something like this: 
![](https://github.com/maptime/dc/blob/gh-pages/img/vzdataset.png)

This is the same table that we saw back on DC's Open Data site. At the top of the table, we see the field title, like `comments`, and the field type, like `string`. Here, you can change the field name, sort the data, add new columns, and more. Different field types will have different kind of visualization options when we get to the map. Since the date field came in as a string, we'll need to change it. 

9. Find the `requestdate` date column and click on `string` underneath it. Change the field type to `date` and confirm the type change. 

Our data is good to go! Now let's move over to the map. 

10. At the top of the screen, click on "Map View."

We should see something like this: 

![](https://github.com/maptime/dc/blob/gh-pages/img/vzmap.png)

On the right hand side of the page we see a bunch of different options to make our map. Click around some and explore. 

## Styling Data

The first thing we can do is look at how to style our data in different ways. 

1. On the right hand side, click on the paintbrush. This is the wizards panel. Play around with the different styles and suboptions -- what wizard options display what kind of information? Which kinds of wizard options don't make sense for the kind of data we have? This is where the field type comes into play -- some wizard options are only available for some field types. 
2. Move over to the `Torque` category and change the time column to `requestdate` -- this is why we changed this field type earlier! 
3. Click on the `Category` option and change the column to `usertype`. You can change the stroke and the colors of the user types if you like. At a glance here we can see where there's a concentration of pedestrian requests or biker requests. 

![](https://github.com/maptime/dc/blob/gh-pages/img/vzcategory.png)
![](https://github.com/maptime/dc/blob/gh-pages/img/vzpeds.png)
![](https://github.com/maptime/dc/blob/gh-pages/img/vzbikes.png)

## Filtering Data 

If we want to only see biker data, we can make it so. 

1. In the side panel click on the graph icon for `Filters`.
2. Select `usertype` as the column to filter by, and deselect `pedestrian`, `car driver`, and `null`.

![](https://github.com/maptime/dc/blob/gh-pages/img/vzfilter.png)

If you want to try some more advanced filtering, you can check out the SQL option and enter some SQL queries. 

## Pop-ups 

Now we can edit what will happen when you click on or put your mouse over one of the points of your map. In the side panel, click on the comment icon for `Infowindow`.

1. Decide what fields you want to appear in your popup, and if you want it to be an on-click popup or an on-hover popup. 

![](https://github.com/maptime/dc/blob/gh-pages/img/vzpopup.png)

To get more advanced, you can switch to HTML and do some custom markup.

## Adding More Data and Making a Map

If you'd like to add more data to your map, maybe bike lanes or other transportation data that would help you tell your story, you can click the blue `+` button at the top of the side panel. This will require you to make a map -- right now we are simply looking at a spatial representation of our dataset. A map is when we add another dataset to create a map layer, where we can do more styling. 

## Creating Your Own Data

You can also create data directly in CartoDB. 

1. In your map, on the upper right there's a plus sign ![](https://github.com/maptime/dc/blob/gh-pages/img/addlayerbutton.png). If the tab is expanded it says `Add New Layer`. Click that to create a new layer. Then pick `Add an empty layer.` 

![](https://github.com/maptime/dc/blob/gh-pages/img/addemptylayer.png)

Now let's start drawing our data. 

2. There's a circle with a plus on it at the bottom right. ![](https://github.com/maptime/dc/blob/gh-pages/img/addatabutton.png) Click it. This is where you add data to your layer. 

![](https://github.com/maptime/dc/blob/gh-pages/img/pointslinespolygons.png)

Then it will ask you if you are adding a point, line or polygon. Points are good for specific places (stores, restaurants, bike racks, etc.), lines are good for routes (maybe bike trails or something) and polygons are best for areas -- neighborhoods, for example.

3. Pick which one you are adding. Remember that each layer can only be one type of data -- all points, all lines, or all polygons.

4. Then you can click to add your data. For points, click once. For lines and polygons, click once for each vertex. When you're done, click the `Done` button.

Now you've created a feature! We can also add attributes to our data. Click on your feature and click the three lines, which is `edit data`.

![](https://github.com/maptime/dc/blob/gh-pages/img/editdatapolygon.png)

It will automatically have fields for `name` and `description`. You can also click `Add new column` to create more.

![](https://github.com/maptime/dc/blob/gh-pages/img/addingdata.png)

Make sure you change the name of your new layer too! Otherwise it will just be `untitled_table` which isn't very helpful. To do that, click the tab to bring it out, then double click on the name of the layer to change it.

![](https://github.com/maptime/dc/blob/gh-pages/img/renametable.png) 

(Note that this will only rename the layer in this map. If you want to change the name of the data itself, which will help you organize your data better, click where it says `View of untitled_table` and change it there. ) 

Your new data will behave exactly like other data in CartoDB -- you can change symbology, add hover and click behavior, and more.

## Adding Elements

If we haven't added extra data, we need to make this visual representation of the dataset into a map to add a title, legend, and other good map stuff.

1. Add the top right of your map click `Visualize`, and then `Create Map`.

Now we see some more options available to us! We should see something like this: 

![](https://github.com/maptime/dc/blob/gh-pages/img/vzelements.png)

2. Click on `Add title item` and give your map a title:

![](https://github.com/maptime/dc/blob/gh-pages/img/vztitle.png)

## Publishing Your Map 

Now our map is ready to go! We can publish this out in a few different ways: sharing links with friends, embedding it onto a web page or blog post, or adding it to another app using CartoDB.js. 

![](https://github.com/maptime/dc/blob/gh-pages/img/vzpublish.png)

## Learn More about CartoDB

* The Map Academy: http://academy.cartodb.com/
* CartoDB Documentation: http://docs.cartodb.com/
* MaptimeNYC's favorite SQL Statements for CartoDB: http://blog.cartodb.com/maptime-entry/
* Free Your Maps from Web Mercator!: http://blog.cartodb.com/free-your-maps-web-mercator/