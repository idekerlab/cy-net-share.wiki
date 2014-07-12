# CyGraphShare User Guide (Beta)

## Introduction
CyNetShare is a very simple web application to share [Cytoscape](http://www.cytoscape.org/) generated network visualizations as interactive web-based views.  The only requirement to share your network visualizations is upload the files in public location (Dropbox public folder, your own web server, etc.).

Currently, this is in beta.  If you have any problems, please send them from issue tracker. 

## How to Use

### Share Single Network File
#### Prepare your data (Cytoscape 3.1 or later)
1. Visualize your networks in Cytoscape
1. Select the network you want to export
1. Select _File-->Export-->Network..._
1. Save your network as Cytoscape.js JSON file (.cyjs)
1. (Optional) Export your custom Visual Style file as JSON (_File-->Export-->Style..._)
1. Put your files in public locations (e.g. Dropbox shared folder)
1. Copy the file URL

#### Share Your Network
1. Open _CyNetShare_ [project web site](http://idekerlab.github.io/cy-net-share/)
1. Paste the network file URL to the _Graph URL_ text box
1. (Optional) Paste the location of your custom Style JSON file
1. Press __Visualize__ button

### Share as Gist

