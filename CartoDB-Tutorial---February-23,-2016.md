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

### Your Maps

![](https://github.com/maptime/dc/blob/gh-pages/img/yourmaps.png)

### Your Datasets
![](https://github.com/maptime/dc/blob/gh-pages/img/yourdatasets.png)

### Connect dataset:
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
8. Click `Add Layer` at the bottom of the screen. You might have to do this a few times -- for some reason it fails inexplicably. 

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
2. We'll visualize this dataset by user type first. Click on the `Category` option and change the column to `usertype`. You can change the stroke and the colors of the user types if you like. At a glance here we can see where there's a concentration of pedestrian requests or biker requests. 

![](https://github.com/maptime/dc/blob/gh-pages/img/vzcategory.png)
![](https://github.com/maptime/dc/blob/gh-pages/img/vzpeds.png)
![](https://github.com/maptime/dc/blob/gh-pages/img/vzbikers.png)



## Filtering Data 



## Adding Elements

## Publishing Your Map 

