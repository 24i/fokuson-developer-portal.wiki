[Back](https://bitbucket.org/nordija/fokuson-developer-portal/wiki/Set-top%20boxes)
[Find the code here](https://bitbucket.org/nordija/widget-intro-workshop-multiscreen/src/master/widgets/multi-screen/MediaInfoResponsiveDemoWidget/)
[download](https://bitbucket.org/nordija/fokuson-developer-portal/downloads/nordija-fokuson-developer-portal-959550e18065.zip)

Introduction
------------
These instructions will get you an up and running on your local machine for development of your own widget.
A widget consists basically of cascading style sheets, PNG images and some javascript that conforms to the widget API. Widgets can be skinned and a widget can contain many skins and languages. Language support sets to be added to the STB. This section describes through an example the insides of widgets and widget development. The name of the example widget is: MediaInfoRevoDemoWidget.  In this example, we will create a 
small widget that can display some program-information.

----------------------------

### Prerequisites

-   Clone your widgets-customer repository. You can find more information on how to get started in the README file of the repository.

-   Knowledge of JavaScript 

-   Basic knowledge of [Mootools](https://mootools.net/more/docs/1.6.0)

-   [NodeJs](https://nodejs.org/en/ )

### Table of contents

-   [Widget API documentation](#markdown-header-widget-api-documentation)
-   [1. Widget creator](#markdown-header-1-widget-creator)
-   [2. File structure](#markdown-header-widget-2-file-structure)
    -   [Descriptor](#markdown-header-descriptor)
    -   [Resources](#markdown-header-resources)
    -   [Skins](#markdown-header-skins)
-   [2.1 Widget script](#markdown-header-21-widget-script)

[3. Widget scripting](#markdown-header-3-widget-scripting)

-   [3.1 Widget HTML / CSS](#markdown-header-31-widget-html-css)
    -   [3.1.1 HTML:](#markdown-header-311-html)
    -   [3.1.2 Css:](#markdown-header-312-css)
-   [3.2. Adding interactivity:](#markdown-header-32-adding-interactivity)
    -   [3.2.1 Defining DOM elements](#markdown-header-321-defining-dom-elements)
    -   [3.2.2 Getting the title of the widget from the language.json file](#markdown-header-322-getting-the-title-of-the-widget-from-the-languagejson-file)
    -   [3.2.3 Creating navigate-able panels](#markdown-header-323-creating-navigate-able-panels)
    -   [3.2.4 Rendering program meta-data](#markdown-header-324-rendering-program-meta-data)
    -   [3.2.5 Handling remote control key-events in the widget - switching channels](#markdown-header-325-handling-remote-control-key-events-in-the-widget-switching-channels)

------------------------------------------------------------------------
### Widget API documentation

Obtain a full view of the widget API by deploying the client-doc-\*.war file and pointing your browser to:  


``` syntaxhighlighter-pre
http://hudson.nordija.dk/client-doc/widget-api/
```
------------------------------------------------------------------------


# 1. Widget creator #
The easiest way to start developing a new widget, is by creating one through the Widget Creator Script.

1.  Open a terminal/command cline window and navigate to the folder of your repository.

2.  To start the widget creator script run: `npm run create`.

3.  Follow the instructions and read [here](https://bitbucket.org/nordija/fokuson-widget-creator/src/master/readme.md) for more details. 

4.  For this example we will choose `Revo` because we will use some Revo components.

5.  For this example we will use `MediaInfoDemoWidget` as widget's name and  `revo-demo-widgets` for its package.

6. Once the widget is created it needs to be built and deployed. Read instructions [here](https://bitbucket.org/nordija/fokuson-developer-portal/wiki/How%20to%20build%20and%20deploy%20a%20widget%20in%20ITV%20Administration%20console).

After taking these steps, the widget will have been created and you can find it in its own folder inside the `revo-demo-widgets` folder.

# 2. File structure #

If you examine the folder of the newly created widget, you will see the following structure

``` syntaxhighlighter-pre
MediaInfoDemoWidget/
  MediaInfoDemoWidget.js
  descriptor.xml
  resources/
    MediaInfoDemoWidget.html
    language.json
  skins/
    fokuson/
      720p/
        MediaInfoDemoWidget.css
```
#### Descriptor

The descriptor.xml contains metadata about the widget necessary for deployment of the widget. You probably won't need to change it, and it falls outside the scope of this document to describe it further.

#### Resources

The resources folder contains the widget's HTML file and a JSON file which defines translations for the widget's translatable strings.

#### Skins

A widget can contain any number of skins. Each skin is a folder in the skins folder containing a stylesheet for every resolution the skin supports.

## 2.1 Widget script ##

In the above, `MediaInfoDemoWidget.js` is the widget's script file. This contains all the logic of the widget and this is where you'll spend most of your time developing.

The MediaInfoDemoWidget widget's script file looks like this:
```
#!javascript
/*global fokusEnv, Logger, FokusOn*/
/*jslint white:false, browser:true*/

fokusEnv.define("MediaInfoDemoWidget", [ "FokusOn", "REVO" ], function (FokusOn, REVO) {

    return REVO.Widget.extend({
        initialize: function (initParams) {
            this.parent(initParams);
            this.loadCSS("MediaInfoDemoWidget.css");


        },
        render: function () {
            // This will load HTML from skinPath and if its not there
            // it will load the one from resources                                      
            var elem = $(this.initParams.id);
            if (! $defined(elem)) {
                //loading the html template see ButtonRevoDemoWidget.html
                this.loadSkinnableWidgetHTML({
                    "onComplete": function (elem) {
                        this.setupElems(elem);
                    }.bind(this)
                });
            } else {

            }
        },
        setupElems: function (elem) {


        }
    });
});
```

The comments at the top of the file are for the benefit of JSLint, which is a tool that can help you to make fewer bugs in your script code. (http://www.jslint.com/).

Then the widget definition follows. MediaInfoDemoWidget is defined in the global fokusEnv environment and requires the FokusOn and REVO variables. An instance of a REVO Widget class is returned, which you can read about in the API documentation. It contains 3 functions:

**initialize**: this is the widget's constructor and contains the most code from the start. Line by line it does the following: First it calls the constructor of the widget's parent class and pass it the arguments it was itself called with. Then it loads the widgets stylesheet. This is all necessary boilerplate code that you probably will never need to change.

**render**: this method gets called the first time the widget is displayed and the first time the widget is shown after the menu language of the TV portal has been changed. Line by line it does the following: First, it checks if there already is a html element defined for the widget. Then, loadSkinnableWidgetHTML is called with an options object. The first time it is called, it loads the widget's HTML and injects it in the DOM. Subsequent call are ignored. The "onComplete" option is the function that gets called when the HTML has been loaded and injected. In this case, setupElems is called from the onComplete method. It gets passed the widget's element as an argument, and here we can setup all html elements we want to use in our widget. Remember that render gets called the first time the widget is shown, after the language has been changed.

**setupElems**: this is the callback to loadWidgetHTML that we supplied in render. This is where we are going to set up the GUI of our widget.

# 3. Widget scripting #

## 3.1 Widget HTML / CSS ##

The most efficient workflow when working with widgets is to start with the widget's HTML. This allows designer to create a static HTML mockup which can serve as a starting point for the widget. For this reason, we will start by doing that.

If you open resources/MediaInfoDemoWidget.html, this is what you will see: `<div id="MediaInfoDemoWidget" class="BACKGROUND_NORMAL"> </div>`

This is the widget's HTML element. The most important thing to notice is that the widget's element is required to have an ID which is the the widget's name. This is important, because it allows us to scope all the widget's styling without risking affecting other widgets.

Any css styling can be added to `skins/fokuson/MediaInfoDemoWidget.css`

As we are making a media-info widget as part of this tutorial, we have set-up the following HTML / css:

### 3.1.1 HTML: ###
```
#!html
<div id="MediaInfoDemoWidget" class="widget">
    <div class="panel panel-top">
        <div class="widget-title-bar margin-overscan-left margin-overscan-top">
            <span class="widget-title">WIDGET TITLEe</span>
            <span class="widget-context-title">CONTEXT TITLE</span>
        </div>
    </div>
    <div class="panel panel-middle">
        <div id="extended-program-info" class="pad-overscan-left panel-pad-top pad-overscan-right">
            <div class="main-column">
                <div class="title text text-title text-multiline-ellipsis">Program 1</div>
                <div class="subtitle text">
                    <span class="channelName text-highlight2">Channel 1</span>
                    <span class="programDuration text-highlight2">
                        <span class="time startdate show-separator">Today</span>
                        <span class="time starttime">15:00</span>
                        <span> - </span>
                        <span class="time endtime">16:00</span>
                    </span>
                </div>
                <div class="genre">News program</div>
                <div class="description text"></div>
                <div class="button button-primary watch-button"></div>
                <div class="cover"></div>
            </div>
        </div>
    </div>
</div>
```
  

### 3.1.2 Css: ###

``` 
#!css
#MediaInfoDemoWidget .widget-title-bar {
    display: inline-block;
}

#MediaInfoDemoWidget .icon-arrow-left {
    position: absolute;
    height: 26px;
    width: 26px;
}

#MediaInfoDemoWidget .icon-arrow-right {
    position: absolute;
    height: 26px;
    width: 26px;
}

#MediaInfoDemoWidget #extended-program-info .show-separator:after{
    content: "|";
    padding: 0 2px;
}

#MediaInfoDemoWidget #extended-program-info .title {
    font-size: 34px;
    max-height: 82px;
    line-height: 38px;
    width: 630px;
    padding-right: 20px;
    padding-bottom: 2px;
}

#MediaInfoDemoWidget #extended-program-info .subtitle {
    height: 32px;
    width: 630px;
    padding-top: 5px;
    padding-right: 20px;
    font-size: 24px;
}
#MediaInfoDemoWidget #extended-program-info .subtitle > * {
    height: 32px;
    line-height: 32px;
    white-space: nowrap;
}
#MediaInfoDemoWidget #extended-program-info .subtitle .channelName {
    margin-right: 10px;
}

#MediaInfoDemoWidget #extended-program-info .description {
    position: absolute;
    top: 160px;
    bottom: 5px;
    width: 1150px;
    overflow: hidden;
    float: left;
    clear: left;
}

#MediaInfoDemoWidget .panel-bottom {
    height: 163px;
    margin-top: 0px;
    border-top:1px solid #20272f;
    border-bottom:1px solid #20272f;
}

#MediaInfoDemoWidget #extended-program-info {
    position: absolute;
    top: 0px;
    left: 0px;
    right: 0px;
    bottom: 0px;
    padding-top: 24px;
}

#MediaInfoDemoWidget #extended-program-info .main-column {
    position: absolute;
    display: inline-block;
    top: 25px;
    bottom: 25px;
    left: 65px;
    right: 64px;
    vertical-align: top;
}

#MediaInfoDemoWidget #extended-program-info .watch-button{
    position: absolute;
    top: 400px;
    left: 0;
    overflow: hidden;
    float: left;
    clear: left;
    margin-bottom: 0;
}

#MediaInfoDemoWidget #extended-program-info .watch-button:not(.selected){
    border-bottom: 2px solid #20272f;
}

#MediaInfoDemoWidget #extended-program-info .main-column > .cover {
    position: absolute;
    top: 0px;
    right: 0px;
    height: 142px;
    width: 251px;
    display: inline-block;
    background-size: contain;
    background-repeat: no-repeat;
    background-position: center right;
    background-image: url("https://m.files.bbci.co.uk/modules/bbc-morph-news-waf-page-meta/2.3.0/bbc_news_logo.png");
}

#MediaInfoDemoWidget #extended-program-info .main-column > .cover.no-cover {
    display:none;
}

#MediaInfoDemoWidget #extended-program-info .genre {
    clear: left;
    color: #8f969e;
    line-height: 28px;
    font-size: 24px;
}

#MediaInfoDemoWidget #extended-program-info .genre:not(.hide) {
    display: inline-block;
}
```

If we reload the tv portal and launch the widget, this is what we should see:

![1.png](https://bitbucket.org/repo/zXXabno/images/154024682-1.png)
## 3.2. Adding interactivity: ##

The widget still doesn't do anything, but we're about to change that.

###  3.2.1 Defining DOM elements  ###

In the setupElems function, add the following code:

``` 
#!javascript
// Define all html elements we want to use in our widget
 
// -- Define the widget title element
this.widgetTitleElement = elem.getElement(".widget-title");
this.contextTitleElement = elem.getElement(".widget-context-title");
 
// -- Define the outermost infoPanel element that will contain all information of the current program
var programInfoElement = elem.getElement("#extended-program-info")
 
// -- Define the individual sub-elements that will render pieces of information of the current program
this.descriptionElement = programInfoElement.getElement(".description")
this.watchButton = programInfoElement.getElement(".watch-button")
this.titleElem = programInfoElement.getElement(".title")
this.genreElem = programInfoElement.getElement(".genre")
this.channelNameElem = programInfoElement.getElement(".channelName")
this.startdateElem = programInfoElement.getElement(".startdate")
this.starttimeElem = programInfoElement.getElement(".starttime")
this.endtimeElem = programInfoElement.getElement(".endtime")
this.coverElem = programInfoElement.getElement(".cover")
```

What we are doing here, is saving a reference to all the DOM elements we want to use in our code. By looking up each element and saving a reference to the element, we can later modify the contents of these elements or use an element to create an interactive REVO panel.
###  3.2.2 Getting the title of the widget from the language.json file  ###

Now we can start by changing the contents of the widget title element, to display the actual title of this widget in the right language. Because we saved a reference to the title elements, we can easily change the contents of these elements by adding the following code to the setupElements function, underneath the previous code we added to this function:

``` 
#!javascript
// Render the widget title
this.widgetTitleElement.setText(this.getProperty("breadcrumb.header"));
this.contextTitleElement.setText(this.getProperty("breadcrumb.subheader"));
```

You will notice that we are calling a function named `getProperty` with a string value to define the values for the header and the subheader of the widget.   `getProperty` is a function that exists on the Widget class (in the above example `this` refers to the widget itself) and can be used to get a value from the widgets' `language.json` file. The function takes a string as it's parameter, which should correspond to a language key defined in the `language.json` file. In the `language.json` file it is possible to define the same key, for different languages. The value returned is thus the translated value for a language key, in the currently selected GUI language.   In order to load some translated values from the `language.json` file, we need to define some language keys and values for the currently selected GUI language (for this tutorial this is english). Let's open the widgets' `language.json` and do this. For this tutorial we got the following language keys and values, so go ahead and paste the following into the widget's `language.json` file:

  

``` 
#!javascript
{
    "en-GB": {
        "iconTitle": "Mediainfo Demo Widget",
        "breadcrumb.header": "Demo widgets",
        "breadcrumb.subheader": "Media info demo",
        "program.info": "No program information",
        "program.description": "No program description.",
        "button.label.watch": "Watch program",
        "no.title": "No title",
        "no.channels": "No channels available.",
        "time.format": "HH:mm",
        "today": "Today",
        "tomorrow": "Tomorrow",
        "yesterday": "Yesterday",
        "0x10x0": "Movie",
        "0x10x1": "Crime",
        "0x10x2": "Movie Adventure",
        "0x10x3": "Movie Science Fiction",
        "0x10x4": "Comedy",
        "0x10x5": "Serie Soap",
        "0x10x6": "Movie Romance",
        "0x10x7": "Movie Drama",
        "0x10x8": "Adult",
        "0x20x0": "News",
        "0x20x1": "News Weather Report",
        "0x20x2": "News Magazine",
        "0x20x3": "News Documentary",
        "0x20x4": "News Interview",
        "0x30x0": "Entertainment",
        "0x30x1": "Quiz",
        "0x30x2": "Show",
        "0x30x3": "Talkshow",
        "0x40x0": "Sports",
        "0x40x1": "Sports Events",
        "0x40x2": "Sports Magazines",
        "0x40x3": "Sports Football",
        "0x40x4": "Sports Tennis",
        "0x40x5": "Sports Teams",
        "0x40x6": "Sports Athletics",
        "0x40x7": "Sports Motor",
        "0x40x8": "Sports Water",
        "0x40x9": "Sports Winter",
        "0x40xA": "Sports Equestrian",
        "0x40xB": "Sports Martial",
        "0x50x0": "Youth",
        "0x50x1": "Youth Pre-school",
        "0x50x2": "Youth 6 to 14",
        "0x50x3": "Youth 10 to 16",
        "0x50x4": "Youth Educational",
        "0x50x5": "Cartoons",
        "0x60x0": "Music",
        "0x60x1": "Music Pop Rock",
        "0x60x2": "Music Classical",
        "0x60x3": "Music Folk",
        "0x60x4": "Music Jazz",
        "0x60x5": "Music Opera",
        "0x60x6": "Music Ballet",
        "0x70x0": "Culture",
        "0x70x1": "Culture Performing Arts",
        "0x70x2": "Culture Fine Arts",
        "0x70x3": "Culture Religion",
        "0x70x4": "Culture Popular",
        "0x70x5": "Culture Literature",
        "0x70x6": "Culture Film",
        "0x70x7": "Culture Experimental Film",
        "0x70x8": "Culture Press",
        "0x70x9": "Culture New Media",
        "0x70xA": "Culture Magazines",
        "0x70xB": "Culture Fashion",
        "0x80x0": "Economics",
        "0x80x1": "Economics Documentary",
        "0x80x2": "Economics Advisory",
        "0x80x3": "Remarkable People",
        "0x90x0": "Science",
        "0x90x1": "Science Nature",
        "0x90x2": "Science Technology",
        "0x90x3": "Science Medicine",
        "0x90x4": "Science Expeditions",
        "0x90x5": "Science Social",
        "0x90x6": "Science Further",
        "0x90x7": "Science Languages",
        "0xA0x0": "Leisure",
        "0xA0x1": "Leisure Travel",
        "0xA0x2": "Leisure Handcraft",
        "0xA0x3": "Leisure Motoring",
        "0xA0x4": "Leisure Fitness",
        "0xA0x5": "Leisure Cooking",
        "0xA0x6": "Leisure Shopping",
        "0xA0x7": "Leisure Gardening",
        "0xB0x0": "Original Language",
        "0xB0x1": "Black and White",
        "0xB0x2": "Unpublished",
        "0xB0x3": "Live Broadcast",
        "0xB0x4": "3D",
        "0x990x0": "Other",
        "0x00x0": "Other",
        "0x00x1": "Other",
        "0x00x2": "Other",
        "0x00x3": "Other",
        "0x00x4": "Other",
        "0x00x5": "Other",
        "0x00x6": "Other",
        "0x00x7": "Other",
        "0x00x8": "Other",
        "0x00x9": "Other",
        "0x00xA": "Other",
        "0x00xB": "Other",
        "0x00xC": "Other",
        "0x00xD": "Other",
        "0x00xE": "Other",
        "0x00xF": "Other",
        "0x10xa": "Other",
        "0x10x9": "Other",
        "0x60x7": "Other",
        "0x60x8": "Other",
        "genre.unknown": "Other"
    }
}
```

 
  
If you are wondering what all the codes in the bottom (like 0x60x7) are there for: these are genre codes, codes that represent a specific program genre which is embedded into each programs meta-data. The values are the translated english genres that belong to each genre-code.

  
If we reload the widget, we should now see the following: (notice that the widget header/subheader in green at the top now matches with the values we defined for the keys `breadcrumb.header` and `breadcrumb.subheader in the language.json file`)


![2.png](https://bitbucket.org/repo/zXXabno/images/2693368015-2.png)

### 3.2.3 Creating navigate-able panels ###

Besides modifying the contents of the DOM, it would be great if we could handle key-events from the remote control as well. This is useful for example if we want to the user to be able to navigate in our widget and interact with the widget. This is where the so called 'panels' come into play. To demonstrate this, add the following code to the `setupElems` function, again below the previous code we added:

```
#!javascript
// Setup panels
// -- Setup program information panel
this.programInfoPanel = new REVO.LayoutPanel({
    element: programInfoElement,
    visible: true
})
// -- Setup program description panel
this.descriptionPanel = new REVO.ScrollableTextPanel("", {
    element: this.descriptionElement
})

// -- Setup watch program button
this.watchButton = new REVO.Button(this.getProperty("button.label.watch"), {
    element: this.watchButton,
    onSelect: function(){ fokusEnv.widgetManager.hideWidget(this) }.bind(this)
})

// Add the panels to the widget
this.addSubPanel(this.programInfoPanel)
this.programInfoPanel.addSubPanel(this.descriptionPanel)
this.programInfoPanel.addSubPanel(this.watchButton)
this.watchButton.activate()
```

This merits an explanation. `REVO.LayoutPanel` is an extension of the `REVO.Panel` class which is the basic abstraction for a view to which you may add 'subPanels' and that can handle key events from the remote control. A `REVO.LayoutPanel` provides navigation of its subpanels in the direction specified (if no direction is specified, the default direction is vertical). It expects an element from the DOM as an argument which must contain all elements for any subPanels that you might add to this panel.

The `REVO.ScrollableTextPanel` also extends the `REVO.panel` class, so it can also handle key-events from the remote control and it also expects a DOM element as an argument. What this panel can do however, is handle scrolling of text through button presses on the remote control when the panel contains more text than fits in the container element.

`REVO.Button` also extends the `REVO.panel` class, so it can also handle key-events from the remote control and it also expects a DOM element as an argument. This panel also expects a `onSelect` parameter to be specified. Here we can specify a function that needs to be executed when the user presses the `OK` button on the remote control when the button is activated. In this case we want the widget to be hidden when we press OK, so we can see the videoplayer that is positioned behind the widget playing the program.

Adding the `programInfoPanel` as a subpanel to the widget (this refers to the widget in the above), enables it to receive key events for the widget and possibly handling and consuming them. As a default because we didn't specify a navigation direction, the panel handles up and down keys for navigation. Because we are adding both `this.descriptionPanel` and `this.watchButton` as sub-panels to `this.programInfoPanel`, we will be able to navigate between both of these panels. Because we are activating `this.watchButton`, this panel will be active by default. Upon pressing the up-key on the remote, `this.descriptionPanel` will be activated.

In the case where the description panel contains more content than fits inside the dimensions we specified for the `descriptionElement` in our css file, the content will automatically become scrollable by pressing the up/down keys on the remote.

For demonstrational purpose we will now add some dummy-text to the descriptionPanel, so we can see that the navigation between our panels now works as expected. Add the following code to the `setupElems` function: 

```
#!javascript 
    this.descriptionPanel.setText(
        "Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium " +
        "doloremque laudantium, totam rem aperiam, eaque ipsa quae ab illo inventore veritatis et " +
        "quasi architecto beatae vitae dicta sunt explicabo. Nemo enim ipsam voluptatem quia voluptas " +
        "sit aspernatur aut odit aut fugit, sed quia consequuntur magni dolores eos qui ratione voluptatem " +
        "sequi nesciunt. Neque porro quisquam est, qui dolorem ipsum quia dolor sit amet, consectetur, " +
        "adipisci velit, sed quia non numquam eius modi tempora incidunt ut labore et dolore magnam aliquam " +
        "quaerat voluptatem. Ut enim ad minima veniam, quis nostrum exercitationem ullam corporis suscipit " +
        "laboriosam, nisi ut aliquid ex ea commodi consequatur? Quis autem vel eum iure reprehenderit qui in " +
        "ea voluptate velit esse quam nihil molestiae consequatur, vel illum qui dolorem eum fugiat quo voluptas " +
        "nulla pariatur?")
```
  
If we followed all the steps above correctly, the widget should now look like the image below and we should be able to navigate between our button and the description text:  

![3.png](https://bitbucket.org/repo/zXXabno/images/68832975-3.png)


If everything looks as expected, we should now remove the above dummy text from our code again as it is no longer needed.

### 3.2.4 Rendering program meta-data ###

We now got to a point where our widget is starting to look more complete, but there is still a lot of static information on the screen that is hard-coded in our HTML template (like program title, genre, start / end times etc). In order to change this we are going to retrieve some information about the currently playing channel and program, and then add this information into the DOM elements we defined in our `setupElems` function. To keep our program-info logic nicely seperated from the rest of our widget-code we are going to create a new function called `renderMediaInfo`. Make it so that it looks like the code below:  

```
#!javascript
/**
 * Render all program information
 */
renderMediaInfo: function () {
    // Define am empty program object that we can use in the case a channel does not return a valid program
    var emptyProgram = {"program": false, "id": -1, "vendorId": "-1", "timeshiftEnabled": false, "productionYear": ""}

    // Ask the channelManager for information about the currently selected channel and
    // the program that is currently playing on the channel
    this.currentChannel = fokusEnv.channelManager.getCurrentChannel();
    this.currentProgram = (this.currentChannel && fokusEnv.epgManager.getCurrentProgram(this.currentChannel.id)) 
        || emptyProgram;
    this.currentChannelIndex = (this.currentChannel && fokusEnv.channelManager.getChannelIndexById(this.currentChannel.id));

    // Define the start & end times for the current program
    var startTime = $defined(this.currentProgram.starttime) ? this.currentProgram.starttime : this.currentProgram.startTime;
    var endtime = $defined(this.currentProgram.endtime) ? this.currentProgram.endtime : this.currentProgram.endTime;

    // ## PROGRAM META DATA
    // -- Show all the program-related meta-data such as program title, genre etc.
    this.titleElem.innerHTML = this.currentProgram.title;
    this.channelNameElem.innerHTML = $defined(this.currentChannel.longName) ? this.currentChannel.longName 
        : ($defined(this.currentChannel.shortName) ? this.currentChannel.shortName : "")
    this.genreElem.innerHTML = this.currentProgram.genre ? this.getProperty(this.currentProgram.genre) 
        : this.getProperty("Other");
    this.starttimeElem.innerHTML = startTime ? new Date(startTime).format(this.getProperty("time.format")) : "";
    this.startdateElem.innerHTML = startTime ? new Date(startTime).prettyPrint(this.getProperty.bind(this)) : "";
    this.endtimeElem.innerHTML = endtime ? new Date(endtime).format(this.getProperty("time.format")) : "";

    // ## PROGRAM DESCRIPTION
    // -- Retrieve extended information on the current program
    fokusEnv.epgManager.getProgramInfo(this.currentProgram.id, function (programInfo) {
        // Set description text
        if (programInfo.description) {
            this.descriptionPanel.setText(programInfo.description);
        } else {
            this.descriptionPanel.setText(this.getProperty("program.description"));
        }
    }.bind(this));

    // ## COVER IMAGE
    // Get the url for the coverimage if the current program:
    var coverImage = fokusEnv.epgManager.getProgramImageUrl(this.currentProgram.id, 250, 140, {"fit": "outside"});
    // -- Add 'no-cover' class by default
    if (this.coverElem) {
        this.coverElem.addClass("no-cover");
        this.coverElem.style.backgroundImage = '';
    }

    // -- Wait with showing the image until the cover image is loaded
    var coverObject = new Image();
    coverObject.onload = function () {
        if (this.coverElem) {
            this.coverElem.removeClass("no-cover");
            this.coverElem.style.backgroundImage = 'url("' + coverObject.src + '")';
        }
    }.bind(this)

    // -- Try to load the cover image
    if (this.currentProgram.hasImage) {
            coverObject.src = coverImage;
    }
}

```
The top of this function is where we are doing the actual retrieval of program-information. The FokusOn platform contains certain `managers`. These managers contain a lot of different helper functions that enable us to retrieve different kinds of information. In this case we use the `ChannelManager` to retrieve the current channel that the user is on, and the `epgManager` to retrieve information about the current program on this channel. We store all of this information in variables so we can easily access the information throughout other places in our widget where we will need it later.

Secondly, we put in the relevant program information into the our metadata-related DOM elements which we defined earlier in our `setupElems` function.

After this we ask the `epgManager` for detailed information about the current program. This detailed information will contain the complete description for the program. Once we have retrieved this detailed information, we update the text value of out `descriptionPanel` with the complete program description.

Finally, we will try to load the cover image for the current program. If there is none, or if it can not be loaded for some reason, the `coverElem` will get a class `no-cover` which causes the cover element to be hidden.

Now that our function to display program-information is done, all that is left in order to see this information on the screen is to call this function. Let's add the following code to the bottom of our `setupElems` function:

``` syntaxhighlighter-pre
// Render program information
this.renderMediaInfo()
```

If we refresh our widget, it should now look something like this (depending on what program is currently playing):

![4.png](https://bitbucket.org/repo/zXXabno/images/3477937820-4.png)

### 3.2.5 Handling remote control key-events in the widget - switching channels ###

All the information about the current program we want to display, is now visible in our widget. It would be great however, if we could switch channels while we are in the widget, and have our widgets' UI react on this change and update the program information accordingly. In order to do this, we need to make it possible for the widget to react on the channel up/down remote control events. After that, the widget needs to be made aware whenever a new channel has been selected, so that it can load new program information.

Let's start by handling the channel up/down remote control key events. In order to do this add the following code to the widgets' initialize function:

```
#!javascript
// Handle the channel up / down key events
this.registerKeyEventHandler(KeyEvent.KEY_CHANNEL_UP, function(){
    if(this.currentChannelIndex || this.currentChannelIndex === 0){
        fokusEnv.channelManager.playChannel(this.currentChannelIndex - 1)
    }
}.bind(this))
this.registerKeyEventHandler(KeyEvent.KEY_CHANNEL_DOWN, function(){
    if(this.currentChannelIndex || this.currentChannelIndex === 0){
        fokusEnv.channelManager.playChannel(this.currentChannelIndex + 1)
    }
}.bind(this))
```
The registerKeyEventHandler is a function that registers a function to handle a specific key event, so this is a great point to define some custom logic to handle different key-presses. What we are doing here is defining handlers for both the KEY\_CHANNEL\_UP and the KEY\_CHANNEL\_DOWN events. For both the the `channel_up` and the `channel_down` key we are calling the `playChannel` function on the `channelManager`. We are supplying the `this.currentChannelIndex` that we defined earlier in our `renderMediaInfo` function, and are either adding or subtracting one from this value so we can select either the next or the previous channel.

With this logic in place, our widget will be able to change the channels upon pressing remote control keys. You will notice however that our widget is not reacting to the change of the channel yet (the same program information is still displayed on screen). In order to have our widgets' UI update automatically whenever the channel has been changed, we need some additional logic. We need to add the following code to the bottom of the `initialize` function of the widget:

```
#!javascript
// Observe when the currently selected channel index changes, so we can react on this change
// and show program info for the newly selected channel
this.observe(fokusEnv.channelManager, "onChannelIndexChanged", this.refreshMediaInfo.bind(this));
```

Now, our widget is 'observing' an `onChannelIndexChanged` event that is being emitted by the `channelManager`. `observe` means that the widget will automatically remove the listener for this event when the widget is destroyed (it will clean up this form of event listener). Whenever the channel index is changed, we will call the `refreshMediaInfo` function. We need to define this function, so let's create it in our widget and make it look like the following:

``` 
#!javascript
/**
 * Refresh all media info
 */
refreshMediaInfo: function () {
    if (this.programInfoPanel) {
        this.renderMediaInfo()
    }
},
```

This function will check if `this.programInfoPanel` has been defined (which happens in the `setupElems` function) to make sure that the widget has been rendered before. If this is the case, it will then call our previously defined function `renderMediaInfo` which will load and then display the program information of the currently selected program. This results in the program info of the newly selected channel being displayed on the screen.

If you reload the widget, you will notice that when you press the channel up/down keys on the remote, the program information is updated to match the information of the newly selected channel and program.   This concludes this tutorial.

[Back to top](#markdown-header-introduction)