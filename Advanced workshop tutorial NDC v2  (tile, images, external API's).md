## Introduction ##

This tutorial is based on the advanced track workshop held in Nordija's developers conference in October 2019. In the workshop we discussed some topics regarding the WhatsOn tiles such as how to create a new tile, how to add images in different ways and how to use an external library in our tile. 
Here you can read about this topics which will help you develop your own tiles.

The code created for the workshop can be found [here](https://bitbucket.org/nordija/nordija-development-resources/branch/ndp-30-9-advanced).

If you don't know what a whatsOn tile is, [this](https://bitbucket.org/nordija/fokuson-developer-portal/wiki/WhatsOn) article might be helpful to you.

## Create a new tile. ##

The first step in this tutorial is to create a new tile in a new or in an existing widget. You can create a new tile from scratch or you can use the widget creator [script](https://bitbucket.org/nordija/fokuson-widget-creator/src/master/readme.md) to create a responsive widget with tile (choose react-tile). 

In [this](https://bitbucket.org/nordija/fokuson-developer-portal/wiki/Create%20a%20simple%20multi-screen%20tile) tutorial you can read all the necessary instructions that will help you create your tile if you haven't create one before. 

If you have created a tile using the widget creator script it should look like in the picture below in this first step.

![resp_tile.png](https://bitbucket.org/repo/zXXabno/images/888933083-resp_tile.png)

## Adding Images ##

If you have created a tile using the widget creator script you may see that the image is added using the `<img>` jsx tag. Of course this is not the only way to add images.

Below you will find a description on how you can add images in your widgets and as follows in you tiles.

*  Using the <img> jsx tag

You can add an image by using the <img> jsx tag. In this case you can simply add the following line of code in your component's `render` function. 

```
#!javascript
 <img alt="decorative" src={imagePath} />
```
What worths to be mentioned is that you cannot retrieve you image via the relative path 
`./skins/revo2/responsive/images/puppy.jpeg` as an example.

Instead you need to get your skins path programmatically as shown below.

```
#!javascript

const imagePath = `${widget.getSkinPath()}/images/puppy.jpeg`;

```


*  Adding an image via css 

Another very straightforward way to add an image in a widget or a tile is to create a div and then adding the image of you choice as a background image. In this case the syntax is the one that you already know as a developer and you can normally use the relative path for your image in you css. 

Bellow you can see the code you can add in your component's `render` function and in your `css`.

**Syntax without the relative path**

render function
```
#!javascript
 const style = {
       backgroundImage: `url("${imagePath}")`,
 };
return(
  <div className="image" style={style} />
)

```
**Syntax with the relative path**

render function
```
#!jsx
<div className="tile TileResponsiveDemoWidget">
   <div className="image" />
</div>
```


```
#!css

.TileResponsiveDemoWidget .image{
    background-image: url("./images/puppy.jpeg");
    background-repeat: no-repeat;
    height: 100%;
}

```
You may also notice that we added an extra `div` with class TileResponsiveDemoWidget that contains all the tile's content (one image in our case) and that in our stylesheet we are using both the tile's and the image's classes. This is a recommended technique to follow as it protects all the other widgets or tiles to get affected from our styling accidentally.

*  Use the fokusOn react component <Image>

Alternatively, you can use the react component <Image> which can be loaded from the ReactComponents. You can see that the ReactComponents are defined in the the tile's JavaScript file `TileResponsiveDemoWidgetTile.js` 
as follows   `const ReactComponents = ReactComponentsFactory(widget)`.

Then you can use the code below in your `jsx` file to add the image.

```
#!jsx
const { Image } = ReactComponents;

render() {
  return(
      <Image className="puppy" src={url} />
  )
}
```

**The image scaler**

The fokusOn client-portal offers the option to scale the image on load. With the image scaler you have the option to scale an image in two different ways, inside and outside. The picture below is a graphical representation of these options.  

If you choose the outside option then the scaler will calculate the the closest in size dimension and with that as a reference, it will try to make sure that the container is filled but this also means that the image will overflow the container on one side.
  
With choosing the inside option the scaler will resize and fit the whole image in the container of your choice.

![image-scaler.png](https://bitbucket.org/repo/zXXabno/images/1051470042-image-scaler.png)

When scaling an image on load you can specify either both or the dimensions you want or one of them.
It makes sense to specify only one dimension if you think that it is more important for your design.
It is recommended for performance reasons that if you are creating widgets or tiles for set-top boxes to load an image it the dimensions you want it to appear.

*Syntax*

In order to use outer side scaler with dimensions 100x100 you need to add `_o100X100` to the image filename.
To use the inner side you need to change 'o' to 'i' (`_i100X100`). If you need to specify only one side you can write something like `_i-1x100` or `_o100x-1`.

In our example we could for example change the `imagepath` to:

```
#!javascript
const imagePath = `${widget.getSkinPath()}/images/puppy_o300x-1.jpeg`;
```

The last step in our workshop's part about images was to change the size of the image dependently on the screen size.
To do so we need to use the helper object that's on the widget and is called `responsiveHelper`. This object will help you retrieve useful information such as the screen size, the screen's orientation etc.

As an example you can use this information as follows in order to load a different size picture if the screen's width is bigger or smaller that 300 pixels.


```
#!javascript

const basePath = `${widget.getSkinPath()}images/`;
let imagePath;

if (widget.responsiveHelper.screenSize.width > 300) {
   imagePath = `${basePath}puppy_o300x-1.jpeg`;
} else {
   imagePath = `${basePath}puppy_o150x-1.jpeg`;
}
```

## Use an external API ##

The next section of the workshop was to add weather information to our tile using an external API. First we added some configurations to our tile so that we can choose from the ITV administration console for which city we'll show the weather information. Adding configurations like that enables us to reuse the tiles and having for example the same tile multiple times in a view in order to show the weather in our favourite cities.

We won't describe here how we can add configurations as in the sixth section on [this](https://bitbucket.org/nordija/fokuson-developer-portal/wiki/Create%20a%20simple%20tile%20for%20set-top%20box) tutorial you can read how you can do it.

Remember that if you are adding a new configuration or an option in an existing tile then you need to build the widget that contains the tile and deploy it again.

The configurations we need to add to our tile for this workshop can be found below. Add this code to the `descriptor.xml` file of the widget that contains the tile.


```
#!xml

<configurations>
    <configuration>
        <valueType>STRING</valueType>
        <param>location</param>
        <optional>false</optional>
        <option>
            <value>2617227</value>
            <text>Lyngby</text>
        </option>
        <option>
            <value>2643743</value>
            <text>London</text>
        </option>
        <option>
            <value>5128638</value>
            <text>New York</text>
        </option>
    </configuration>
</configurations>
```
**Fetch the data**

To begin with this part of the workshop we created a new widget which we named `OpenweathermapService`. This widget contains the  whole logic of retrieving the weather data. Of course this logic could be in the same widget as the tile but we would like to point out our strong preference of creating distinct and reusable pieces of code.

We used the widget creator script as previously to create our widget. We chose `grunt` for the `OpenweathermapService` widget.

Next, we need to get the Openweathermap package. Find the package [here](https://www.npmjs.com/package/openweather-apis).

The next step was to define the `openweatherGetAllWeather` module that can be used by other widgets. 

You need a api key for the weather api, you can create one [here](http://openweathermap.org/appid#get).

You need to change `OpenweathermapService_main.js` file. 
Add these two lines on the top of the file to require the external library and your own key.



```
#!javascript

const weather = require('openweather-apis');
const ownKey = 'adc5ffd8f0ea57a08bf9afe810c339db';
```
Next we are defining the openweatherGetAllWeather module which retrieves the weather data for a city given a city id.

```
#!javascript

fokusEnv.define('openweatherGetAllWeather', ['FokusOn'], function defineOpenweatherGetAllWeather() {
        return function getAllWeather( lang, cityId, callback) {
          if (cityId && lang) {
            // English - en, Russian - ru, Italian - it, Spanish - es (or sp),
            // Ukrainian - uk (or ua), German - de, Portuguese - pt,Romanian - ro,
            // Polish - pl, Finnish - fi, Dutch - nl, French - fr, Bulgarian - bg,
            // Swedish - sv (or se), Chinese Tra - zh_tw, Chinese Sim - zh (or zh_cn),
            // Turkish - tr, Croatian - hr, Catalan - ca
            weather.setLang(lang);
            // set city by ID (recommended by OpenWeatherMap)
            weather.setCityId(cityId);
            // check http://openweathermap.org/appid#get for get the APPID
            weather.setAPPID(ownKey);
            weather.getAllWeather(function getAllWeatherCallback(err, JSONObj) {
              Logger.info(JSONObj);
              callback(err, JSONObj);
            });
          }
        };
      });
```
Then we need to require the module we just created in our tile's definition in `TileResponsiveDemoWidget_main.js` file. 

Change these parameters 
```
#!javascript

fokusEnv.define('TileResponsiveDemoWidgetTileResponsive',
['FokusOn', 'React', 'ReactComponentsFactory'], (FokusOn, React, ReactComponents) => 
TileResponsiveDemoWidgetTileResponsive(FokusOn, this, React, ReactComponents));

```
to these, to include the `openweatherGetAllWeather` module.

```
#!javascript

fokusEnv.define('TileResponsiveDemoWidgetTileResponsive',
['FokusOn', 'React', 'ReactComponentsFactory', 'openweatherGetAllWeather'], (FokusOn, React, ReactComponents, openweatherGetAllWeather) => 
TileResponsiveDemoWidgetTileResponsive(FokusOn, this, React, ReactComponents, openweatherGetAllWeather));
```

The `openweatherGetAllWeather` parameter needs to be added to the `TileResponsiveDemoWidgetTile.js` file and to `TileResponsiveDemoWidgetTileTemplate.jsx`.

The next step is to change `TileResponsiveDemoWidgetTileTemplate.jsx` so that we can save to the component's state the weather of the selected city from the configurations. The file should looks as follows. 


```
#!jsx

// eslint-disable-next-line no-unused-vars
module.exports = (React, ReactComponents, widget, openweatherGetAllWeather) => {
  // Retrieve the image path
  const imagePath = `${widget.getSkinPath()}/images/puppy.jpeg`;
  return React.createClass({
    getInitialState() {
      return {
        weather: undefined,
      };
    },

    componentWillMount() {
      openweatherGetAllWeather(
        'en',
        this.props.tile.selectedConfigurations.location,
        (err, weather) => {
          if (err) {
            Logger.error(err);
            return;
          }
          this.setState({ weather });
        },
      );
    },
    // Render text and image for the tile
    render() {
      return (
        <div className="widget-tile">
          <div className="tile-title">Demo tile</div>
          <div>This is a text in a Responsive Demo Tile.</div>
          <img alt="decorative" src={imagePath} />
        </div>
      );
    },
  });
};

```

In the line `this.props.tile.selectedConfigurations.location`, we are getting the city id from the configurations and we are using it in the `openweatherGetAllWeather` module to get the weather for the city.
The data returned from the api looks like in the picture below.

![dataweather.png](https://bitbucket.org/repo/zXXabno/images/2953730374-dataweather.png)

**Display the data**

In this section we will display the weather data of our choice in our tile. We will display the name of the city, the temperature, the respective weather icon  and a photo of the city. 
 
First we need to add to our images folder the images of the cities we want to display in our tiles. Then, we need to made the following changes in our `TileResponsiveDemoWidgetTileTemplate.jsx` file.


```
#!jsx

 getInitialState() {
    return {
      weather: undefined,
      weatherText: 'Loading...',
      weatherIcon: '',
      temperature: '',
      city: '',

    };
  },
  componentWillMount() {
    openweatherGetAllWeather(
      'en',
      this.props.tile.selectedConfigurations.location,
      (err, weather) => {
        if (err) {
          Logger.error(err);
          return;
        }
        const weatherIcon = `http://openweathermap.org/img/w/${weather.weather[0].icon}.png`;
        const weatherText = weather.weather[0].description;
        const temperature = Math.floor(weather.main.temp);
        const city = weather.name;
        this.setState({
          weather, weatherText, weatherIcon, temperature, city,
        });
      },
    );
  },
  // Render text and image for the tile
  render() {
    const {
      weatherText, weatherIcon, temperature, city,
    } = this.state;
    let classImage;
    if (city === 'London') {
      classImage = 'imagelondon';
    } else if (city === 'New York') {
      classImage = 'imagenyc';
    } else {
      classImage = 'imagelyngby';
    }
    return (
      <div className="widget-tile">
        <div className="tile-title">{city}</div>
        <div>{weatherText}</div>
        <div>{temperature}</div>
        <div>&#8451;</div>
        <img className="wicon" src={weatherIcon} alt="Weather icon" />
        <div className={classImage} />
      </div>
    );
  },
```

First in the `getInitialState` function we initialize the state of the weather, the temperature, the text and the icon that describe the weather and the name of the city.

Next in the `componentWillMount` function we fetch all the weather data we want to show in the tile and we are updating the state of the component.

Finally, in the `render` function we are giving to the `div` that contains the image the class name that corresponds to the city for which we are displaying the weather. Of course in this function all the info is rendered to our tile.

To conclude, if we make those changes, add some styling and then add three tiles in our view each of those is configured to show a different city then the whatsOn view should looks as shown in the picture below.

![final.png](https://bitbucket.org/repo/zXXabno/images/1334724713-final.png)

This demonstrates clearly how tiles in combination with their configurations can be reusable.