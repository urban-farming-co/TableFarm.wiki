# Technical User Guide

## How to push a new version to docker hub

1. build the image  
`docker build -t <username>/<image_name> .`
1. check the image - run it and have a wee look at localhost:4000  
`docker run -t -p <new port>:4000 urbanfarmingco/tablefarm:<sometag>`
1. push to docker hub  
`docker push urbanfarmingco/tablefarm:<sometag>`
1. copy from docker hub to bluemix. (it is possible to push directly to bluemix, but it is so much more frustrating!) 
`cf ic cpi urbanfarmingco/tablefarm:<sometag> registry.ng.bluemix.net/tablefarm/tablefarm:<newtag>`

## How to set up Arduino 
1. Download and install - follow instructions on their website.  
2. from the Arduino folder for your sketches, clone the arduino code repo  
