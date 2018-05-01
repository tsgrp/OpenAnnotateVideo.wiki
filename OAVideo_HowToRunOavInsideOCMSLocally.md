# How to run OAVideo inside OCMS (iframe) locally

## 1. Start up your Alfresco and alfrescoPostgreSQL as usual.

## 2. Install a separate Apache for cross domain websites communication (CROS, iframe)

Download [Apache here](https://www.apachelounge.com/download/). For example, httpd-2.4.33-win64-VC15.zip. After download is done, unzip it, then move inner `Apache24` folder into your development folder (e.g. C:\, C:\dev).

Next, go into `Apache24\conf` folder and make a backup on the httpd.conf file, then open `Apache24\conf\httpd.conf` w/ your fav text editor. Scroll all the way to the bottom in that file, copy and paste below text, then save the file.

```
<VirtualHost *:80>
    ServerName localhost
    AllowEncodedSlashes On
 
    ErrorLog logs/APPLICATION_SERVER-error_log
    CustomLog logs/APPLICATION_SERVER-access_log common
 
    # Optionally forward all root requests (ex. http://foo.com redirects to http://foo.com/hpi
    RewriteEngine on
    RewriteRule ^/$ /hpi [PT]

    ProxyRequests On
    proxyPass /OpenContent http://localhost:8080/OpenContent
    ProxyPassReverse /OpenContent http://localhost:8080/OpenContent

    ProxyPass /alfresco http://localhost:8080/alfresco
    ProxyPassReverse /alfresco http://localhost:8080/alfresco

    ProxyPass /share http://localhost:8080/share

    # HPI - Build
    ProxyPass /hpi http://localhost:8080/hpi
    ProxyPassReverse /hpi http://localhost:8080/hpi

    # HPI - Watch
    # ProxyPass /hpi http://localhost:9000
    # ProxyPassReverse /hpi http://localhost:9000

    # OAVideo
    ProxyPass /OpenAnnotateVideo http://localhost:4200
    ProxyPassReverse /OpenAnnotateVideo http://localhost:4200

    # OA
    ProxyPass /OpenAnnotate http://localhost:8080/OpenAnnotate
    ProxyPassReverse /OpenAnnotate http://localhost:8080/OpenAnnotate
</VirtualHost>
```

Please start the httpd by simply double clicking on `Apache24\bin\httpd.exe`.

## 3. Start up OAVideo in Watch mode for development

cd into `OpenAnnotateVideo\trunk\code`, then run `npm run start`. Webpack will build the OAVideo application from its src folder and keeps watch task on it for development.

P.S. `npm run start` is simply a shortcut for `webpack-dev-server --env.MODE=dev --port=4200 --env.project=edge --env.overlay=edge2`. OAVideo uses "Edge2" project/overlay as its default setting.

## 4. Start up OCMS and open up a media file

You can access your local built OCMS by going to `http://localhost/hpi/`, login with your account, then search and click on a media file. The OAVideo application should show up on the right hand side inside the #divView <div>. Now you are all set. Lastly, when you make changes (html/css/js) in the OAVideo src folder, the console Webpack should be able to pick up the changes and reload the page automatically for you.

## 5. (Optional) Update the httpd.conf file if you want to run OCMS under watch development mode

Please comment out below for the HPI build one,
```
# HPI - Build
ProxyPass /hpi http://localhost:8080/hpi
ProxyPassReverse /hpi http://localhost:8080/hpi
```

and uncomment out below watch task one.
```
# HPI - Watch
# ProxyPass /hpi http://localhost:9000
# ProxyPassReverse /hpi http://localhost:9000
```

Restart the httpd server for your setting to get affected.

## 6. Extra

* do not need to change any path inside index.html.
* do not place any index.html in your project's env folder.
* please uncomment below lines if your httpd is not working correctly.
   * LoadModule proxy_module modules/mod_proxy.so
   * LoadModule proxy_http_module modules/mod_proxy_http.so
   * LoadModule rewrite_module modules/mod_rewrite.so
