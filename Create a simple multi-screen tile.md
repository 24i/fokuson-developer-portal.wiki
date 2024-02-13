[Back](https://bitbucket.org/nordija/fokuson-developer-portal/wiki/Multiscreen)

Introduction
------------
WhatsOn consist of Views menu an its tile submenus. Views are a collection of widget tiles. The views are configured in the ITV administration console and all configuration options will be provided by the widget tile itself. The widget tile is defined by a widget uploaded to our widget store. Tile is basically an item with content. One widget can contain multiple tiles.

This tutorial will guide you through the steps that are necessary to create your own multiscreen tile.


Prerequisites
-------------
-   Clone your widgets-customer repository. You can find more information on how to get started in the README file of the repository.
- A widget in which we will create the tile. You can read a tutorial on how to create a new multiscreen widget [here](https://bitbucket.org/nordija/fokuson-developer-portal/wiki/Widget%20development%20-%20Creating%20a%20multi-screen%20widget%20from%20scratch) and [here](https://bitbucket.org/nordija/fokuson-developer-portal/wiki/How%20to%20build%20and%20deploy%20a%20widget%20in%20ITV%20Administration%20console) on how to deploy one.
- WhatsOn widget needs to be deployed in order to be able to initiate tiles
- One or more template images for the tile, basically an image for the tile's layout

Table of contents
-----------------
- [1. File Structure](#markdown-header-1-file-structure)
- [2. Descriptor.xml](#markdown-header-2-descriptorxml)
- [3. Main JavaScript File](#markdown-header-3-main-javascript-file)
- [4. Tile's JavaScript File](#markdown-header-4-tiles-javascript-file)
- [5. Tile's jsx file](#markdown-header-5-tiles-jsx-file)

## 1. File Structure ##
Once you have created and built your new responsive widget you should have in the folder of your chosen package a new folder name as your widget. The widget created for this tutorial is called `DemoTileResponsiveWidget` and the file structure of its folder looks as follows.

```
#!pre
DemoTileResponsiveWidget/
  descriptor.xml
  DemoTileResponsiveWidget.js
  resources/
    language.json
  skins/
    revo2/
      responsive/
        DemoTileResponsiveWidget.css
  src/
    components/
        DemoTileResponsiveWidgetRoot.jsx
    controllers/
        DemoTileResponsiveWidgetController.js
    DemoTileResponsiveWidget_main.js
```

Inside the `resources` folder we need to add a new folder which we will name `tile-templates` and it will contain all the template images that are used from the tiles in our widget. A template image is just an image that shows the layout of the tile. In our case where we only have one tile and one template we will add to the folder the `DemoTileTemplate.png` image which looks like it shown below.
This template image will be shown in the ITV administration console once the tile is created.

![tile template.png](https://bitbucket.org/repo/zXXabno/images/3215822012-tile%20template.png)

Moreover, we need to create two more files for our tile. The first file is called `DemoTileResponsive.js` and should be put in the src folder, while the second one is called `DemoTileResponsiveTemplate.jsx` and should be located inside the components folder.

Finally the new structure is the one that follows.
```
#!pre
DemoTileResponsiveWidget/
  descriptor.xml
  DemoTileResponsiveWidget.js
  resources/
    language.json
  skins/
    revo2/
      responsive/
        DemoTileResponsiveWidget.css
  src/
    components/
        DemoTileResponsiveTemplate.jsx
        DemoTileResponsiveWidgetRoot.jsx
    controllers/
        DemoTileResponsiveWidgetController.js
    DemoTileResponsive.js
    DemoTileResponsiveWidget_main.js
```

## 2. Descriptor.xml ##

The first file we are editing is the `Descriptor.xml` file. A full explanation about this file and what needed to be added can be found in section 2 in [this](https://bitbucket.org/nordija/fokuson-developer-portal/wiki/Create%20a%20simple%20tile%20for%20set-top%20box) tutorial for creating a tile for set-top boxes. The final version of the file can be seen below. Note that what differs in the descriptor files of the tiles is that in the tile for set-top boxes the `navigationType` is set to REMOTE whereas in the responsive one is set to TOUCH.


```
#!xml
<?xml version="1.0" encoding="UTF-8"?>
<tns:widgetDescriptor css_class="DemoTileResponsiveWidget" id="DemoTileResponsiveWidget"
                      version="@REVISION@" xmlns:tns="http://www.nordija.com/itv/widget_descriptor"
                      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                      xsi:schemaLocation="http://www.nordija.com/itv/widget_descriptor http://www.nordija.com/itv/widget_descriptor">
    <package>demo-widgets</package>
    <name>DemoTileResponsiveWidget</name>
    <description>Responsive widget and a demo tile </description>
    <widgetDeployType>NORMAL</widgetDeployType>

    <languages defaultLang="@DEFAULT_LANGUAGE@">
        @LANGUAGES@
    </languages>
    <aspects defaultAspect="16x9">
        <aspect>16x9</aspect>
        <aspect>4x3</aspect>        
    </aspects>

    <buildInfo>
        <coreVersion>@CORE_VERSION@</coreVersion>
        <revision>@REVISION@</revision>
        <date>@DATE@</date>
    </buildInfo>
    <tiles>
        <tile id="DemoTileResponsive" name="Demo Tile">
            <description>Show a text and an image.</description>
            <templates>
                <template>
                    <id>DemoTileResponsiveTemplate</id>
                    <url>resources/tile-templates/DemoTileResponsiveTemplate.png</url>
                </template>
            </templates>
            <navigationType>TOUCH</navigationType>
        </tile>
    </tiles>
</tns:widgetDescriptor>
```

Every time that a change in Descriptor.xml is made ie. adding configuration or a new tile, the widget need to be rebuild. Next you need to delete it and re-deployed in the ITV administration console. When this is done you should be able to add your new tile in a WhatsOn view under the tab `Multiscreen`. If a tile was already in a view then a change was made and the widget was rebuilt, in order to see that change you need to remove it from the view and add it again.

## 3. Main JavaScript File ##

The main Javascript file in our widget is the `DemoTileResponsiveWidget_main.js` and the code that was generated from widget creator script can be also seen below.


```
#!javascript
import rootFactory from './components/DemoTileResponsiveWidgetRoot.jsx';
// eslint-disable-next-line no-unused-vars
import controller from './controllers/DemoTileResponsiveWidgetController.js';

fokusEnv.define(
  'DemoTileResponsiveWidget',
  ['FokusOn', 'ReactWidget', 'React', 'ReactDOM', 'ReactComponentsFactory'],
  function defineWidget(FokusOn, ReactWidget, React, ReactDOM, ReactComponentsFactory) {
    return ReactWidget.extend({
      initialize: function initialize(initParams) {
        // call the parents of ReactWidget's initialize function with the initParams
        this.parent(initParams);
        // Load the css for current skin of the widget
        this.loadCSS('DemoTileResponsiveWidget.css');

        // Load the language file for the widget
        this.getResourceAsJson(
          'resources/language.json',
          this.setProperties.bind(this),
          function onError(message) {
            Logger.error(
              'NOT able to load resource for widget (' +
                this.initParams.id +
                '). ',
              message
            );
          },
          false
        );

        // Load the options file for the current skin of the widget
        this.getResourceAsJson(
          'skins/' + this.initParams.skinName + '/options.json',
          function onComplete(options) {
            this.setOptions(options);
          }.bind(this),
          Class.empty,
          true
        );
      },
      render: function render() {
        if (!$defined($(this.initParams.id))) {
          // Inject the widgets root DOM element in to the DOM tree
          this.injectInWidgetsContainer();

          // Get a instant of the ReactComponents by pass in the widget, This is done so the components can use the widgets function like getProps()
          // eslint-disable-next-line new-cap
          var ReactComponents = ReactComponentsFactory(this);

          // Get the Root react element
          var Root = rootFactory(React, ReactDOM, ReactComponents, this);

          // Render first React component to the widget root DOM element
          this.renderReactRoot(<Root />);
        }
      }
    });
  }
);

```
First we have to import the function demoTileResponsive from `DemoTileResponsive.js` which is located in the src folder as well and by this step is empty. Copy the next line to the top of the file.

```
#!javascript
import demoTileResponsive from './DemoTileResponsive.js'

```

In this file also we need to define the new tile we are about to create. This is done by adding the code below inside the `initialize` function in the `DemoTileWidgetResponsive_main.js` file. `Initialize` function is called the moment that the widget is created and the new tile is defined at the same time.

```
#!javascript
fokusEnv.define('DemoTileResponsive', ['FokusOn', 'React', 'ReactComponentsFactory'], (FokusOn, React, ReactComponents) => {
    return demoTileResponsive(FokusOn, this, React, ReactComponents);
});
```

These are the only changes we need to make in the main JavaScript file exactly like in the tutorial for set-top boxes.

## 4. Tile's JavaScript file ##

The full code that we are going to add in the tile's JavaScript file is demonstrated below.

```
#!javascript
import  demoTileResponsiveTemplate from './components/DemoTileResponsiveTemplate.jsx';
const demoTileResponsive = (FokusOn, widget, React, ReactComponentsFactory) => {
  const ReactComponents = ReactComponentsFactory(widget);
  const DemoTileResponsiveTemplate = demoTileResponsiveTemplate(React, ReactComponents, widget);
  return FokusOn.WidgetTile.extend({
    reactElement: null,
    renderingTarget: 'react',

    renderTemplate(template, callback) {
      if (this.templatePanel) {
        callback(this.templatePanel);
      } else {
        this['render' + template](callback);
      }
    },
    renderDemoTileResponsiveTemplate(callback) {
      this.reactElement = DemoTileResponsiveTemplate;
      callback(true);
    },

    isTemplateValid(templateId, callback) {
      callback(true);
    },

    isConfigurationValid(configuration, callback) {
      callback(true);
    }
  });
};

export default demoTileResponsive;
``` 
To begin with it is very important to add the following lines in the position that is shown above. In that way we are making sure than our widget is rendered as a responsive, react widget.

```
#!javascript
const ReactComponents = ReactComponentsFactory(widget);

```
```
#!javascript
renderingTarget: 'react',

```
Similarly, to the respective file for the non responsive widgets we have four mandatory functions.

1. `renderTemplate` This function renders the template for the tile as it was defined in the descriptor file. The first time it calls the renderDemoTileResponsiveTemplate to create the React element while after it is used for updating.

2. `renderDemoTileResponsiveTemplate`: This is the function in which we are setting up our template similarly to the `setupTemplate` function for [set-top boxes](https://bitbucket.org/nordija/fokuson-developer-portal/wiki/Create%20a%20simple%20tile%20for%20set-top%20box), where we are adding the html to draw the structure of the tile. Instead of adding html, since we are working in React, we are loading the jsx code for the tile which produces React elements.

3. `isTemplateValid`: This function returns always true but is mandatory to be in the code. It can be used to check the validity of the template.

4. `isConfigurationValid`: This function returns always true but is mandatory to be in the code. It can be used to check the validity of the configurations.


## 5. Tile's jsx file ##

The only function that we really need in order to saw a text and an image to our responsive tile is the `render` function. Inside this function we are defining the elements to be rendered. 

```
#!jsx
module.exports = (React, ReactComponents, widget) => {
  let imagePath = widget.getSkinPath() + '/images/puppy2.jpeg';

  return React.createClass({

    render() {
      return (
        <div className="tile">
          <div>This is a text in a Responsive Demo Tile.</div>
          <img src ={imagePath}/>
        </div>
      );
    }
  });
};
```

The file tile for multiscreen can be seen below. 

![resp_tile.png](https://bitbucket.org/repo/zXXabno/images/888933083-resp_tile.png)

This is a stateless tile and remains unchanged. You can start by this simple static template and you can build it up by adding extra functionality or styling.

The responsive widget with a tile that we created can be found in the widget creator [script](https://bitbucket.org/nordija/fokuson-widget-creator/src/master/readme.md). The type you need to choose is `React-tile`. Then of course it needs to be deployed. This code can be used as a template that you can use to build your own responsive widget with tile.

[Back to Top](#markdown-header-introduction)