* This application uses: 
    * ES6 JavaScript syntax. No need underscore.
    * Angular (4) not AngularJS (1)
    * Bootstrap 4+
    * Native HTML5 <video>

* OC's error `RESTContent` while writing chunk to output stream.
   * You can ignore this.
   * This is basically just because alfresco is dealing with starting and stopping videos

* If OCMS says service unavailable where video player should be 
   * Go to http://localhost/hpi/admin
   * Go into views, insurance, docviewer
   * Disable video.js, enable (or disable and re-enable) video annotation 
   * save config
   * refresh HPI

* If you cannot make annotations with a screen shot in them:
   * It is caused by: ... ${ FFMPEG }
   * Need to add this path below in your alfresco tomcat if you don’t have it:
   * C:...\tomcat\shared\classes\alfresco\extension\module\com.tsgrp.opencontent
   * In that folder add the file `opencontent-override-placeholders.properties`
   * The file should contain: `FFMPEG.path=C:/Alfresco/.../imagemagick`or wherever your imageMagick folder is in your alfresco instance in your file explorer.

* If you get a configs error when trying to login to hpi– this means you need to add configs in alfresco
   * We can get these from edge2 or use the Alfresco import/export tool.
   * To get from egde2
      * In edge2, go to admin, tools, config archiver, export to download the configs
      * Then you can create this same folder structure in alfresco repository /hpi/default/configs
   * To use import/export tool.
      * Download import/ export tool.
      * Download edge-configs-{some number}.acp
      * Put the share-import-export-.01.jar in c:/...Alfresco/tomcat/shared/lib.
      * Restart alfresco.
      * Go to http://localhost/share – on left go to tools, import and import the acp file.
      * Note: may still have some configs that need to be imported manually or re-arranged (look at edge2 structure).

 * Don't have a track set up to upload a video (create structure for insurance in alfresco).
   * In your browser, navigate to http://localhost/share.
   * Add a folder called 'Annotations' if there is not one.
   * Add a folder called 'Insurance' if there isn't one - and inside it add folders: 
      * 'claims'
      * 'policies' 
