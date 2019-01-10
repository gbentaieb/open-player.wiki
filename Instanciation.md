# Instanciation

## Basic instanciation
After having installed OpenPlayer in your project (checkout doc [here](https://github.com/gbentaieb/open-player/wiki/Install-via-npm---yarn)), you can instanciate a player using the OpenPlayer API:

```javascript
import OpenPlayer from 'open-player'

const player = new OpenPlayer(container, config);
```

This will create player and launch a video according to the parameters you gave.

## Parameters
### 1. Container

The container is the DOM element that the player will use to render itself.
Example:

- Your html file:
```html
<body>
  <div id="playerWrapper" style="width:640px; height:360px">
    <div id="playerContainer">
  </div>
</body>
```
- Your js file:
```javascript
const container = document.getElementById('playerContainer');
```

The player will modify the style of the container. It will mainly add a 100% width and height, and a black background color. We strongly suggest that you leave this container style blank, and modify only the wrapper element style.

### 2. Config
This is the object that will tell the player the content you want to play, and how you want to customize the player. It is an object with the following parameters:

| name          | description           | default Value  |  required  |
| ------------- |:---------------------:| --------------:|-----------:|
| url           | String. Url of the content | undefined | yes |
| mainColor     | String. Css color. Will be used for the UI color. | '#3f51b5' | no |

Full example:
```javascript
import OpenPlayer from 'open-player';

const container = document.getElementById('playerContainer');
const config = {
  url: 'https://www.dash.com/test.mpd',
  mainColor: '#dd2c00',
}

const player = new OpenPlayer(container, config);
```