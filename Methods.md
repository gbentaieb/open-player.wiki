# Methods

* **loadVideo(config)**: loads a new video, with a new config object. Config is an object (see details [here](https://github.com/gbentaieb/open-player/wiki/Instanciation#2-config))

* **setMainColor(color)**: changes the main color of the player. This color is used for the player ui. Color is a css string.

* **play()**: resume playback

* **pause()**: pause playback

* **destroy()**: Use this to unmount and clean the player. Do not reuse the player instance once this method has been called.