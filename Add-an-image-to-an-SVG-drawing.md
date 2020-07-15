In an SVG drawing, an *"image"* element can be used to display an image inside an SVG drawing.  This means however that the image should be stored in a location which is accessible by the *"image"* element via an URL.  For those who use an SVG editor (e.g. our integrated DrawSvg) it might be useful that the image is displayed both in the editor and in the Node-RED dashboard.  There are different ways to accomplish this, each with their own advantages and disadvantages:

1. The easiest solution might be to use the absolute URL of an online image, because such an image is public available (for all tools).  For example:
   ```
   <image xlink:href="https://www.roomsketcher.com/wp-content/uploads/2016/10/1-Bedroom-Floor-Plans.jpg"\>
   ```
   The advantage is that such public images will be visible in the Node-RED dashboard and also in your SVG drawing editor.
   The disadavantage is that everybody has access to your image, which might be a privacy issue for you ...
   
   TODO moet dit niet via httpaccess????   : You can also make local images online available in Node-RED, e.g. by using a httpIn/httpOut nodes-based flow.  
   
2. It is also possible to use the relative URL of a local image file, which is not public accessible:
   ```
   <image xlink:href="xlink:href="/some_local_file_name"\>
   ```
   The advantage is that the local image is not visible for everybody on the world wide web.
   The disadvantage is that only the Node-RED dashboard can show the image, but it won't be visible in an SVG editor.  For example DrawSvg will show it like this:
   
   Since both DrawSvg and the Node-RED dashboard cannot access this local path, this node will automatically convert the image to a base64 encoded URL.  That way DrawSvg and the dashboard can both display the image, and in the flow file only the local path is being stored.  The disadvantage is that you must enter the path manually in the SVG Source tab sheet.
   
   , which needs to exist (in the directory specified on the 'Settings' tab sheet) on the system where your Node-RED instance is running:
   
3. Load an image and store it into the SVG drawing (as a base64 encoded data URL).  For example when an image is selected via the file selection dialog in [DrawSvg](#DrawSvg-drawing-editor), the entire image bytes will be stored inside the SVG source.  This way you can easily select a local image available on the machine where you are *viewing* your dashboard in a browser.  DrawSvg will convert the image to a base64 encoded string, which is being inserted into the SVG source.
   ```
   <image xlink:href="xlink:href="data:image/png;base64,base64_encoded_image_string_..."\>
   ```
   The advantage is that the image is always available (even in offline setups), since it is stored inside the SVG drawing.
   The disadvantage is that the size of the SVG source string will become huge and full of unreadable data.  Note that SVG string is also stored in the Node-RED flow.json file (since that string is a property of this SVG node), which means the flow.json file size will also become huge! 

Remark: it is ***not*** possible to select local files in DrawSvg.  See [issue](https://github.com/bartbutenaers/node-red-contrib-ui-svg/issues/35).