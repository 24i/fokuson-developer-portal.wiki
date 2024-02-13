[Back](https://bitbucket.org/nordija/fokuson-developer-portal/wiki/Useful%20stuff%20to%20read)

# Discover (former WhatsOn) #

## Introduction to Discover ##

Discover (former WhatsOn) is a Home View of recommendations, suggestions, recordings, live TV, catch up shows, premier movies and much more - a personalised summary of available contents and offers. 
It's a tool that enables the creation of the custom menu your choice. It gives you the flexibility to control fully the structure of your menu and the dynamic content that is shown.

Discover works for both set-top boxes and responsive devices.

Below you can see an example on how Discover can look like.

![whatson-1.png](https://bitbucket.org/repo/zXXabno/images/1247866181-whatson-1.png)

## Discover Architecture ##

Discover consist of two main building blocks, the views menu and the widget tiles submenu in each view.

**Views**

A view is a collection of widget tiles. Views are configured in the ITV administration console and all the configuration options are provided by the widget itself. In the example snapshot of WhatsOn that was added above, the views are the "What is on", the "TV" and the "VOD". 

**Tiles**

Widget tiles are defined in a widget and are deployed when the widget is deployed in the ITV administration console. The tiles are responsible for containing all the content that will be shown in a view in Discover. It is very important to add a `descriptor.xml` file in the widgets that contain tiles as this is where a tile is created. The tiles in the picture above are the "On now", the "Replay", the "Latest recordings" and the "Movies anywhere". These tiles belong to the What is on view which is now selected. By changing the view different tiles will appear.

Each view can contain as many tiles as needed and the user can scroll horizontally inside a view to view all of them. A picture of this architecture is shown below.

![whatson-2.png](https://bitbucket.org/repo/zXXabno/images/1350271333-whatson-2.png)

## Tiles Definition ##

The definition of a tile will be shortly described in this section, as a more detailed explanation on how to create a tile can be found in [this](https://bitbucket.org/nordija/fokuson-developer-portal/wiki/Create%20a%20simple%20tile%20for%20set-top%20box) tutorial.

In order to create a tile in a widget you need to define it in the `descriptor.xml` file  of the widget. 
This is done by adding the following code for example to the file.

```
#!xml
   <tiles>
        <tile id="DemoTile" name="Demo Tile">
            <description>Show a text and an image.</description>
            <templates>
                <template>
                    <id>DemoTileTemplate</id>
                    <url>resources/tile-templates/DemoTileTemplate.png</url>
                </template>
            </templates>
            <navigationType>REMOTE</navigationType>
           <configurations>
              <configuration>
               <valueType>STRING</valueType>
               <param>text</param>
               <optional>false</optional>
               <option>
                 <value>Hello World!</value>
                 <text>The default text</text>
               </option>
               <option>
                 <value>custom</value>
                 <text>custom</text>
               </option>
            </configuration>
         </configurations>
        </tile>
    </tiles>
```
In this example code we can see that under the `<tiles>` tag we can add one or more `<tile>` tags which are creating the tiles of the widget.
For every tile we create we have to add an id, a name, a template image and also we have the option to add configurations that are handled in the ITV administration console.
Very important is to add one `<navigationType>` tag which can take two options to define the kind of the tile, REMOTE for set-top boxes and TOUCH for multiscreen. 
 
Every time that a change in `Descriptor.xml` is made ie. adding configuration or a new tile, the widget need to be rebuild. Next you need to delete it and re-deployed in the ITV administration console. When this is done you should be able to add your new tile in a Discover view under the tab of the navigationType of your choice. If a tile was already in a view then a change was made and the widget was rebuilt, in order to see that change you need to remove it from the view and add it again.

## Discover on ITV administration console ##

You can configure your Discover on the ITV administration console. To do that you need to login and then click the Discover option on the menu at the left side. In the first step in which you don't have any views you should see something like this:

![whatson-3.png](https://bitbucket.org/repo/zXXabno/images/13343045-whatson-3.png)

Choose if you want to create a view for STB or multiscreen by choosing the respective tab.
Click the `Create` in order to create a new view. 
Then as can be seen in the photo below you need to name your view.

![whatson-4.png](https://bitbucket.org/repo/zXXabno/images/364041107-whatson-4.png)

Click on the `Add tile` button to see and add the tiles of your choice. If a deployed widget contains a tile, either a widget that is created from Nordija or a widget that is created from you, then this tile should be visible in this dropdown. Remember that under the STB tab you can find the tiles with navigation type REMOTE while under the multiscreen tab the ones with TOUCH.

By clicking the three vertical dots in the top right corner of the tile (they are only visible when the view is in edit mode so first you need to click to edit the view) and then edit, you can see and edit useful information such as name and description. Moreover, if the tile contains configuration you will be able to configure it. 

![conf.png](https://bitbucket.org/repo/zXXabno/images/181272017-conf.png)

When you finish adding tiles click `Save` to add your view to Discover. You can choose to have as many views as you need for STB and only one for multiscreen, which can contain as many tiles as you need. If you need to remove or add tiles you can always go back and edit the view.
In general, you can have the same tile in a view more than once. An exception to this rule is the `LiveTVTile` tile which is available for STB and can exist only once per view.

![whatson-5.png](https://bitbucket.org/repo/zXXabno/images/4280210712-whatson-5.png)

[Back to Top](#markdown-header-introduction-to-discover)