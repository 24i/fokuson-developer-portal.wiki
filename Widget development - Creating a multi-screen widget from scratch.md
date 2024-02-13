[Back](https://bitbucket.org/nordija/fokuson-developer-portal/wiki/Multiscreen)

### Introduction

This instructions will get you an up and running in developing your own multi-screen widgets from scratch.


------------------------------------

### Prerequisites

-   Clone your widgets-customer repository. You can find more information on how to get started in the README file of the repository.

-   Widget development server

-   Development customer in iTvAdmin

-   Knowledge of JavaScript

-   Basic knowledge of React is a big plus 

-   NodeJs


------------------------------------

### Table of contents

-   [Widget API documentation](#markdown-header-widget-api-documentation)
-   [Empty widget](#markdown-header-empty-widget)
-   [Basic widget layout](#markdown-header-basic-widget-layout)
-   [Widget translations](#markdown-header-widget-translations)
-   [Retrieving channel list](#markdown-header-retrieving-channel-list)
-   [Retrieving program information](#markdown-header-retrieving-program-information)
-   [Retrieving program description](#markdown-header-retrieving-program-description)

------------------------------------ 

### Widget API documentation

``` 
#!jsx
http://hudson.nordija.dk/client-doc/widget-api/
```

------------------------------------  

1. Empty widget
-------------------

You can start creating your responsive widget by creating one through the Widget [Creator](https://bitbucket.org/nordija/fokuson-widget-creator/src/master/readme.md).

1.  Go to the widgets directory and run `npm run create`. In this example we are creating a widget named MediaInfoResponsiveDemoWidget and the package we are choosing is the demo-widgets.
2.  Choose the type of the widget to be React and for resolution choose responsive. You can find the widget you just created in its own folder inside the folder named by the package of you choice. In our case the widget is located in a folder called demo-widgets. Once you widget is created it needs to be built and uploaded to the ITV administration console. You can find more information on how to do that [here](https://bitbucket.org/nordija/fokuson-developer-portal/wiki/How%20to%20build%20and%20deploy%20a%20widget%20in%20ITV%20Administration%20console).
                                               

------------------------------------  

2. File structure
-------------------
The structure of the folder of the new widget is the following.

```
#!javascript
MediaInfoResponsiveDemoWidget/
  MediaInfoResponsiveDemoWidget.js
  descriptor.xml
  resources/
    language.json
  skins/
    fokuson/
      responsive/
        MediaInfoResponsiveDemoWidget.css
  src/
    components/
        MediaInfoResponsiveDemoWidgetRoot.jsx
    controllers/
        MediaInfoResponsiveDemoWidgetController.js
    MediaInfoResponsiveDemoWidget_main.js

```

**Descriptor**

The descriptor.xml contains metadata about the widget necessary for deployment of the widget. You probably won't need to change it, and it falls outside the scope of this document to describe it further.

**Resources**

The resources folder contains a JSON file which defines translations for the widget's translatable strings.

**Skins**

A widget can contain any number of skins. Each skin is a folder in the skins folder containing a stylesheet for every resolution the skin supports.

**Src**

In the components folder all the components that are creating the widget are saved. In this widget we only have one component and the logic for that is in the ` MediaInfoResponsiveDemoWidgetRoot.jsx` file.
The main widget's javascript file - `MediaInfoResponsiveDemoWidget_main.js`- has the following form and it will remain unchanged.

``` 
#!javascript

import rootFactory from './components/MediaInfoResponsiveDemoWidgetRoot.jsx';
import controller from './controllers/MediaInfoResponsiveDemoWidgetController.js';

fokusEnv.define(
  'MediaInfoResponsiveDemoWidget',
  ['FokusOn', 'ReactWidget', 'React', 'ReactDOM', 'ReactComponentsFactory'],
  function defineWidget(FokusOn, ReactWidget, React, ReactDOM, ReactComponentsFactory) {
    return ReactWidget.extend({
      initialize: function initialize(initParams) {
        // call the parents of ReactWidget's initialize function with the initParams
        this.parent(initParams);
        // Load the css for current skin of the widget
        this.loadCSS('MediaInfoResponsiveDemoWidget.css');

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

**initialize**: this is the widget's constructor and contains the most code from the start. Line by line it does the following: First it calls the constructor of the widget's parent class and pass it the arguments it was itself called with. Then it loads the widgets stylesheet. Then, it loads the language file and the options file for the current skin.

**render**: this method injects the widgets root DOM element in to the DOM tree. Then, it gets an instant of the ReactComponents by pass in the widget. This is done so the components can use the widgets function like getProps(). Then gets the Root react element and renders the first react component.

The .jsx file of the widget in the first step looks as follows.

``` 
#!jsx
module.exports = function (React, ReactDOM, ReactComponents, widget) {
    var Text = ReactComponents.Text;
    class Root extends React.Component {
        constructor(props) {
            super(props);
            this.state = {}
        }

        componentWillMount() {
            //This is call when historyBack is called on the widget. The state returned is what was popped from the history stack.
            //To added something to the history stack call widget.pushHistory(state).
            widget.historyPopped = (state) => {
                //set the state returned from the history stack on the React component.
                this.state = state;
                this.setState(state);
            };
        }

        render() {
            return (<Text>Test</Text>);
        }
    }

    return Root;
}
```

In this initial step if you click on the name of your widget in the portal you will see a blank page.

------------------------------------ 

3.1 Basic widget layout
-------------------

In order to create a multi-screen widget from scratch we will start by adding a static layout to our widget, in which we will render a list of channels and information regarding the current program playing.

To begin with, we need to add some styling to our widget by adding the code below to `skins/fokuson/responsive/MediaInfoResponsiveDemoWidget.css`

``` 
#!css
* {
    margin: 0;
    padding: 0;
}

.MediaInfoResponsiveDemoWidget {
    background-color: #111111;
    top: 41px;
    bottom: 90px;
    position: absolute;
    overflow-y: auto;
    overflow-x: hidden;
    /* iOS 11 */
    right: constant(safe-area-inset-right);
    top: calc(constant(safe-area-inset-top) + 41px);
    bottom: calc(constant(safe-area-inset-bottom) + 90px);
    /* iOS 11.2 */
    right: env(safe-area-inset-right);
    top: calc(env(safe-area-inset-top) + 41px);
    bottom: calc(env(safe-area-inset-bottom) + 90px);
}


.MediaInfoResponsiveDemoWidget .text-box {
    float: left;
}

.MediaInfoResponsiveDemoWidget .channel-list{
    overflow-y: scroll;
    width: 50%;
    position: absolute;
    top: 0;
    bottom: 0;
}

.MediaInfoResponsiveDemoWidget .channel-open-icon{
    float: right;
}

.MediaInfoResponsiveDemoWidget .channel-list .nrow{
    height: 50px;
    cursor: pointer;
}

.MediaInfoResponsiveDemoWidget .channel-list .channel-item{
    width: 100%;
    height: 100%;
    display: block;
}

.MediaInfoResponsiveDemoWidget .program-info-container{
    overflow: hidden;
    width: 50%;
    position: absolute;
    top: 0;
    bottom: 0;
    right: 0;
}

.MediaInfoResponsiveDemoWidget .program-image-container{
    margin: 20px 10px;
    height: 200px;
    width: 100%;
    background: none;
}

.MediaInfoResponsiveDemoWidget .program-image-container .component-image-image{
    background-position: left;
}

.MediaInfoResponsiveDemoWidget .program-header{
    font-size: 22px;
    padding: 10px;
}

.MediaInfoResponsiveDemoWidget .program-info-section{
    margin: 0 10px;
    clear: both;
}

.MediaInfoResponsiveDemoWidget .program-info-section .program-info-text{
    float: left;
    margin: 0 5px 0 0;
    word-break: break-all;
}

.MediaInfoResponsiveDemoWidget .program-info-section .program-info-text.sub{
    color: rgba(249,249,249,.5);
    max-height: 100px;
    overflow: hidden;
    text-overflow: ellipsis;
    display: -webkit-box;
    -webkit-line-clamp: 4;
    -webkit-box-orient: vertical;
}

```

  

The second file we will modify to create this basic widget layout is the `MediaInfoResponsiveDemoWidgetRoot.jsx.`

-   Copy and add this code to the beginning of the main function, change the `const {Text} = ReactComponents.Text; ` to the following:
``` 
#!javascript
  const { Text, List, Button, Icon, Image } = ReactComponents;
```
-   Next we add the following three methods below the `componentWillMount` method. `componentWillMount `is a method that is invoked just before the mounting occurs and it's called before` render().`

``` 
#!jsx
    renderChannelListItem(channel) {
            return (
              <Button className={"channel-item"} onClick={function(){}}>
                  <Text>{channel}</Text>
                  <Icon className="channel-open-icon" iconName="arrow-right"/>
              </Button>
            )
        }

        renderChannelList() {
            const channels = ['Channel 1', 'Channel 2', 'Channel 3', 'Channel 4', 'Channel 5', 'Channel 6'];

            return (
              <List className='channel-list'
                    data={channels}
                    rowClass='nrow'
                    itemRender={(channel) => this.renderChannelListItem(channel)}/>
            )
        }
        
        renderProgramInformation() {
            return (
              <div className='program-info-container'>
                  <Text className='program-header'>Currently playing on Channel 1</Text>
                  <Image className='program-image-container'
                         src='https://ak1.picdn.net/shutterstock/videos/7449091/thumb/1.jpg'/>

                  <div className="program-info-section">
                      <Text className='program-info-text main'>Title:</Text>
                      <Text className='program-info-text sub'>Evening news journal</Text>
                  </div>
                  <div className="program-info-section">
                      <Text className='program-info-text main'>Genre:</Text>
                      <Text className='program-info-text sub'>News</Text>
                  </div>
                  <div className="program-info-section">
                      <Text className='program-info-text main'>Description:</Text>
                      <Text className='program-info-text sub'>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor
                          incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi
                          ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu
                          fugiat nulla pariatur.</Text>
                  </div>
              </div>
            )
        }
```
1.    The `renderChannelListItem` method renders a single channel-list item
1.    The `renderChannelList` method renders a list of channels available for the current customer
1.    The `renderProgramInformartion` renders the program information of the selected channel


   

-   Finally, we need to change the React's `render()`method. Reacts render method, this is the entry point from where this widget is rendered. Every time the 'state' changes for this 'component', this method will be invoked to update the UI accordingly. We need to change what is returned in the render function from `<Text>Test</Text`to the code that can be found in the box below.

```
#!jsx
<div>
    {this.renderChannelList()}
    {this.renderProgramInformation()}
</div>
```

After these steps, if we reload the widget it looks very simple and static, as was expected, and without providing any interactivity.

![Webp.net-resizeimage.png](https://bitbucket.org/repo/zXXabno/images/1442830801-Webp.net-resizeimage.png)

------------------------------------------------------------------------

3.2 Widget translations
-------------------


In this section we will add translations to the widget in order to display the correct information of the program in the selected language. If you need more information on how FokusOn's translation system works, visit this link.

In order to do so, we need to delete everything from `language.json` and replace it with the following file which contains the translations of the widgets in two languages.

``` 
#!javascript
{    
    "en-GB": {
        "iconTitle": "Program info demo widget",
        "more":"More",
        "menu":"Menu",
        "close": "Close",
        "programTitleLabel": "title:",
        "programGenreLabel": "genre:",
        "programDescriptionLabel": "description:",
        "currentlyPlayingLabel": "Currently playing on {channelName}",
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
        "0x00xF": "Other"
    },
    "lv-LV": {
        "iconTitle": "MediaInfoResponsiveDemoWidget",
        "more":"More",
        "menu":"Menu",
        "close": "Close",
        "programTitleLabel": "title in latvian:",
        "programGenreLabel": "genre in latvian:",
        "programDescriptionLabel": "description in latvian:",
        "currentlyPlayingLabel": "Currently playing on {channelName}"
    }
}
```

In the `MediaInfoResponsiveDemoWidgetRoot.jsx `file in `renderProgramInformation()` method, replace the following lines in the top box below with the respective lines in the bottom box. This will replace all the static content with translation keys instead of static content.

Before:

``` 
#!jsx
<Text className='program-header'>Currently playing on Channel 1</Text>
```

``` 
#!jsx
<Text className='program-info-text main'>Title:</Text>
```

``` 
#!jsx
<Text className='program-info-text main'>Genre:</Text>
```

``` 
#!jsx
<Text className='program-info-text main'>Description:</Text>
```

  

After:

```syntaxhighlighter-pre
<Text className='program-header' args={{'channelName': 'Channel 1'}}>currentlyPlayingLabel</Text>
```

``` 
#!jsx
<Text className='program-info-text main'>programTitleLabel</Text>
```

``` 
#!jsx
<Text className='program-info-text main'>programGenreLabel</Text>
```

``` 
#!jsx
<Text className='program-info-text main'>programDescriptionLabel</Text>
```
You want be able to see anything different if you reload your widget but after this step the widget can be translated in every language that exists in your `language.json` file.

------------------------------------------------------------------------

3.3 Retrieving channel list
-----------------------
In this step we will retrieve the list of the channels that are available for the current user. We do this by communicating with the` ChannelManager,` which is a part of the FokusOn environment. 
We will do the following changes to  `MediaInfoResponsiveDemoWidgetRoot.jsx.`

-   To do that we add the following method after the `componentWillMount` method to communicate with the channelManager and to save the channels in the widget's state

```
reloadChannels() {
      const channels = fokusEnv.channelManager.getChannelList()
      this.setState({
        currentChannels: channels
      })
    }
```

-   Change the renderChannelListItem method as follows.

Before:

``` 
#!jsx
<Button className={"channel-item"} onClick={()=>{}}>
    <Text>{channel}</Text>
```

After:

``` 
#!jsx
<Button className={"channel-item"} onClick={function(){}}>
    <Text>{channel.name}</Text>
```   
-   We call the `reloadChannels` method from the `componentWillMount` method by adding the line below inside the `componentWillMount` method.

``` 
#!jsx
this.reloadChannels()
```
-   Next, we need to delete the fake channels list we created before.  Delete the line below from `renderChannelList` method.

```
#!jsx
const channels = ['Channel 1', 'Channel 2', 'Channel 3', 'Channel 4', 'Channel 5', 'Channel 6'];
```

You need also to add the channels parameter in renderChannelList method.

``` 
#!jsx
renderChannelList(channels) {....
```
-   Finally we need to change the `render` method. Copy the code below to the render method before the return statement.

``` 
#!jsx
const { currentChannels } = this.state
```

      
Replace the line on the top with line on the bottom.  
     

Before:

``` 
#!jsx
{this.renderChannelList()}
```

After:

``` 
#!jsx
{this.renderChannelList(currentChannels)}
```

By the end of this step the widget looks like in the picture below.

![Webp.png](https://bitbucket.org/repo/zXXabno/images/2467388612-Webp.png)

------------------------------------------------------------------------

3.4 Retrieving program information
------------------------------
In this section we will go through the steps we need to follow in order to load the current program information for the selected channel. We will load the current live-program for the given channel using the epgManager, which is a part of the fokusOn environment. See: http://hudson.nordija.dk/client-doc/widget-api/FokusOn.Managers.Epg.html#.getCurrentProgram

-   We add the following method below the`reloadChannels` method. This method communicates with the epgManager and stores the selected channel and program in the widget's state.

``` 
#!jsx
loadProgramDataForSelectedChannel(channel) {
    const currentProgram = (channel && fokusEnv.epgManager.getCurrentProgram(channel.id))

    this.setState({
            currentlySelectedChannel: channel,
            programForSelectedChannel: currentProgram
    })
}
```

-   In the `renderChannelListItem `method replace the code in the top to the code to the bottom. In that way we add a click-handler on the channel-list items so that we can select a channel.

Before:
``` 
#!jsx
<Button className={"channel-item"} onClick={function () {}}>
```

After:
``` 
#!jsx
<Button className={"channel-item"} 
  onClick={() => { this.loadProgramDataForSelectedChannel(channel); }}
>
```

-   Next we will make some changes to the `renderProgramInformation` method. First we need to change everything before the return statement in order to store different values of the channel and the program in variables. See the changes below.

```
#!jsx
renderProgramInformation(currentlySelectedChannel, currentProgram) {
            if(!currentProgram){
                return null
            }

            const channelName = (currentlySelectedChannel && currentlySelectedChannel.name) || '-'
            const programTitle = currentProgram.title || '-'
            const programGenre = currentProgram.genre || '-'
```

Replace the following lines of code. This will replace our static program information with the actual program information taken from the epgManager.

Before:

```
#!jsx
<Text className='program-header' args={{'channelName': 'Channel 1'}} >currentlyPlayingLabel</Text>
```

```
#!jsx
<Text className='program-info-text sub'>Evening news journal</Text>
```

```
#!jsx
<Text className='program-info-text sub'>News</Text>
```

After:

```
#!jsx
<Text className='program-header' args={{'channelName': channelName}}>currentlyPlayingLabel</Text>
```

```
#!jsx
<Text className='program-info-text sub'>{programTitle}</Text>
```

```
#!jsx
<Text className='program-info-text sub'>{programGenre}</Text>
```

-   The last step will be to change the `render` function so that it can render the program information and the channel name. Replace it with the following code.

```
#!jsx
render() {
    const { currentChannels, currentlySelectedChannel, programForSelectedChannel } = this.state
        return (
            <div>
                {this.renderChannelList(currentChannels)}
                {this.renderProgramInformation(currentlySelectedChannel, programForSelectedChannel)}
            </div>
        );
}
```

------------------------------------------------------------------------

3.5 Retrieving program description
------------------------------


The goal of the final step of this tutorial is to retrieve and display the program's description.

-   We will start by expanding the `loadProgramDataForSelectedChannel()` as can be seen below. This will communicate through the EpgManager `fokusEnv.epgManager.getProgramInfo()` method with a callback and will update the state of the widget with all the retrieved program information 

Before:

```
#!jsx
this.setState({
    currentlySelectedChannel: channel,
    programForSelectedChannel: currentProgram
})


```

After:

```
#!jsx
fokusEnv.epgManager.getProgramInfo(currentProgram && currentProgram.id, function (programInfo) {
    this.setState({
        currentlySelectedChannel: channel,
        programForSelectedChannel: currentProgram,
        selectedProgramDescription: programInfo.description
    })
}.bind(this));
```

-   Now we will update the renderProgramInformation method. First we need to add the `selectedProgramDescription` parameter inside the parenthesis in the function definition. Then we will add the lines that are shown below just after the constants' initialisation. These will initialise the program description as well its image.

```
#!jsx
const programDescription = selectedProgramDescription || '-'
const programImage = (currentProgram && currentProgram.id)
    ? fokusEnv.epgManager.getProgramImageUrl(currentProgram.id, 250, 140, {"fit": "outside"})
    : 'https://ak1.picdn.net/shutterstock/videos/7449091/thumb/1.jpg'
```

Then we need to add the constants we just initialised inside the return arguments and remove their static versions. See below.

Before:
```
#!jsx
src='https://ak1.picdn.net/shutterstock/videos/7449091/thumb/1.jpg'/>
```

```
#!jsx
<Text className='program-info-text sub'>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor ncididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.</Text>
```

After:

```
#!jsx
src={programImage}/>
```

```
#!jsx
<Text className='program-info-text sub'>{programDescription}</Text>


```

-   Finally we change again the render method. The final version of render is the following.

```
#!jsx
render() {
            const {
                currentChannels,
                currentlySelectedChannel,
                programForSelectedChannel,
                selectedProgramDescription
            } = this.state

                return (
                    <div>
                        {this.renderChannelList(currentChannels)}
                        {this.renderProgramInformation(currentlySelectedChannel, programForSelectedChannel, selectedProgramDescription)}
                    </div>
                );
}
```
[Back to top](#markdown-header-introduction)