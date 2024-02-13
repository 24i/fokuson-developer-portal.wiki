## Things to know about the Apple TV Widgets

Apple TV apps uses the Apple TV Markup Language (TVML).
The Apple TV Widgets use the TVMLkit (https://developer.apple.com/documentation/tvmljs) framework, for rendering the UI.

The TVML components that make up the UI are using a subset of the CSS standard.
Therefore, there are some limitations to what you can use CSS for on Apple TV. 
The main limitations are the following,
1) you cannot use hex color codes
2) the CSS is not global, which means that you cannot overwrite CSS Selectors from one widget to another.

## How to deploy the widgets to use the Apple TV theme

All widgets except ATVLauncherWidget need to be deployed in revo2 skin. The ATVLauncherWidget is the widget that controls the loading of the Apple TV theme. The rest of the widgets are using the loaded theme.

Right now, the only skin that is using the theme is the revo2 skin.

## How to use the Apple TV theme

##### There are two parts to the Apple TV Theming.

##### The first part is the definition of the CSS variables.

The definition of the the variables is done in the theme.css file that is located in the ATVLauncherWidget skin folder; note that this is not a real CSS file. It is a list of CSS variables definitions. Remember that variables that are defined here can only contain supported values by the TVML components.

A variable looks like this.

``` css
--primary-contrast: rgba(249, 249, 249, 1);
```

It needs to start with "--" and the value is defined after the ":".

More info on CSS variables can be found here.  
[MDN - Using CSS custom properties (variables)](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)

##### The second part is the use of these CSS variables.

This is done in the Apple TV widgets CSS file. The variables are shared between all the widgets.
The syntax for using a CSS variable defined in the theme.css file, looks like this.

``` css
tv-highlight-color: var(--primary-contrast, rgba(249, 249, 249, 1);
```

The first part is the CSS selector. The second part is inside the parethesis after "var", where we have two values.
The first value is the CSS variable name that we previously defined and the second value is the fallback value that is used if the variable is not defined.

## Using logos and backgrounds from skin folder

The logos and the background that can be changed this way are the following.

* The logo in the top right corner.
* The logo on the about page.
* The background used by the widgets.  

In the ATVLauncherWidget README.md file, you can see the options that are needed to load logos and backgrounds from the skin folder.

Add these two options to the
ATVLauncherWidget/skins/swisscom/appletv_res/options.json

``` json
{
    "logoPath": "images/logo.png"
}
```

The path to a logo image that is located in the skin folder. Example "images/logo.png". The default is the logo that is located in the app resource://logo

``` json
{
    "backgroundPath": "images/background.png"
}
```

The path to the background image that is located in the skin folder. Example "images/background.png". The default is the background that is located in the app resource://background