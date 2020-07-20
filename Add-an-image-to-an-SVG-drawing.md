In an SVG drawing, an *"image"* element can be used to display an image inside an SVG drawing.  This means however that the image should be stored in a location which is accessible by the *"image"* element via an URL.  For those who use an SVG editor (e.g. our integrated DrawSvg) it might be useful that the image is displayed both in the editor and in the Node-RED dashboard.  

There are different ways to provide access to an image, each with their own advantages and disadvantages:

1. Use the ***absolute URL of an online image***, because such an image is public available (for all tools).  
   ```
   <image xlink:href="https://www.roomsketcher.com/wp-content/uploads/2016/10/1-Bedroom-Floor-Plans.jpg"/>
   ```
   It is also possible to use DrawSvg to generate such an *"image"* element, by specifying the public URL as ***HREF*** property:

   ![svg_image_public](https://user-images.githubusercontent.com/14224149/87601907-4d56a580-c6f6-11ea-9837-a1ade11e50ab.gif)
   
   + Advantage: public images will be visible both in the Node-RED dashboard and also in your SVG drawing editor.
   + Disadvantage: everybody on the internet has access to that image, which might be a privacy issue ...
   
   A local image can be stored on Dropbox or whatever public available storage...
   
   Note that it is also possible to use the public URL a local image public, when that image has been made accessible via the Node-RED `httpStatic` setting:

   1. Store the image in a folder, for example:

      ![Image in folder](https://user-images.githubusercontent.com/14224149/87607999-08833c80-c6ff-11ea-90fb-28f692cea29d.png)

   2. Make that folder public accessible via the settings.js file:
      ```
      httpStatic: '/home/pi/node-red-static/', 
      ```
   3. Then that image will be public available via the URL of your Node-RED system: *https://<ip address of Node-RED host>:1880/background.jpg*
   
2. Use the ***relative URL of a local image***, which is not public accessible:
   ```
   <image xlink:href="xlink:href="/some_local_file_name"/>
   ```
   + Advantage: the local image is not visible for everybody on the world wide web.
   + Disadvantage: only the Node-RED dashboard can show the image, but it won't be visible in an SVG editor (which makes it hard to align other SVG shapes on top).  
   One exception to this is the DrawSvg editor, which can visualise local images via a little hack to we have used in the integration: when the DrawSvg editor is opened via the blue button on the node's config screen, the local path will be converted automatically to a base64 encoded URL (similar to option 3).  This means that the image is stored inside the SVG, so DrawSvg can show it.  Once DrawSvg is closed, the base64 encoded URL will be replaced again automatically by the local image path.  Like this:

   ![svg_base64_demo](https://user-images.githubusercontent.com/14224149/87904545-cf303100-ca5e-11ea-9cb7-99e6828b1f56.gif)

   Note in the demo that first DrawSvg cannot display the image, since it cannot access the local path.  But once you have returned to Node-RED and reopened DrawSvg again, from then on DrawSvg can show the image (since Node-RED will replace the local image path by a base64 URL every time you open DrawSVG).

3. Load a local image and store it into the SVG drawing (as a base64 encoded data URL), which means that all the image bytes will be stored inside the SVG source (visualized by the ... in the next snippet):
   ```
   <image xlink:href="xlink:href="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQEASABIAAD..."/>
   ```
   Of course it is possible to convert an image manually to base64 (e.g. using this [online converter](https://www.base64-image.de/)), but it is easier to use DrawSvg to load a local file and convert it to a base64 encoded URL:

   ![svg_image_base64](https://user-images.githubusercontent.com/14224149/87605880-f521a280-c6f9-11ea-8e74-2984d78a441b.gif)

   + Advantage: the image is always available (even in offline setups) for both DrawSvg and the Node-RED dashboard, since the image is stored inside the SVG drawing.
   + Disadvantage: the size of the SVG source string will become huge and full of unreadable (base64 encoded) data.  Note that the SVG string is also stored in the Node-RED flow.json file (since it is a property of this SVG node), which means the flow.json file size will also become huge and unreadable! 

TODO it is ***not*** possible to select local files in DrawSvg.  See [issue](https://github.com/bartbutenaers/node-red-contrib-ui-svg/issues/35).