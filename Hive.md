![Hive](https://35sf8z1suehb4fodtv2gzxhu-wpengine.netdna-ssl.com/wp-content/uploads/2017/03/Hive-1.jpg)

We'll implement a client-side browser-based version of Hive (https://en.wikipedia.org/wiki/Hive_(game)). It's a game I haven't personally played before, but it looks good and it'd be nice to have a copy by making one ourselves ;) I'm open to use any technologies that you think will be easiest to work with, although I imagine we'll use JavaScript.

### Specs:
* Back-end implementation of the game which uses a graph structure to represent hexagon placement
* Interface for selecting, placing, and moving hexagonal pieces using a mouse.
* Interface dynamically zooms based on board size.
* Win condition check
* Representation of stacked pieces (so you can see which pieces are below a beetle)

### Features we could include/cut based on time/desire:
* CPU controlled players (probably a Monte-Carlo tree search or an Alpha-Beta breadth-first search)
* Expansion pieces (ladybug, pill bug, mosquito)
* Customization of initial pieces for each player
* Customizable icons and colors for the pieces