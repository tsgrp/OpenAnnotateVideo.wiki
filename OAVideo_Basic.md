## What is it?

OpenAnnotateVideo (OAVideo) provides a Visible Source alternative for annotating content using a 100% web-based annotation tool. It is also being used as a native web based video and audio player.

OAVideo is configured out of the box to allow Annotations on videos and audios under following formats:

* MP4 (H.264)
* ACC
* MP3
* *More supported formats are coming soon.

## How OAVideo converts its media formats?

We use the free tool [FFmpeg](http://www.ffmpeg.org/) to convert different media file formats to the web standard so browsers can interpret the media formats without any 3rd party library which can cause issues sometimes.

If it is needed, Amazon AWS has a cloud based media trans-coding service called [Amazon Elastic Transcoder](https://aws.amazon.com/elastictranscoder/) which provides a comprehensive suite of advanced transcoding features.

## Supported Platforms and Browsers

* Application Current version: 1.1.0
* Platforms: Windows 10 & 7, and Mac.
* Browsers: Latest Chrome, Firefox, and Safari; Edge and IE11.

## Basic Application Architecture

* [Angular 4.2.4](https://angular.io/) (Main JavaScript Application Framework)
* [Angular CLI 1.4.2](https://cli.angular.io/) (Code Scaffolding)
* [Webpack](https://webpack.github.io/) (Module Bundler)
* LiveReload on Development Server (Auto detect changes and reload application)
* Karma, Jasmine and Protractor (Testing frameworks)
* [bootstrap 4](https://getbootstrap.com) (Main CSS Framework)
* [Socket.io](https://socket.io/) (Providing a bi-directional communication channel between a client and a server)

## Basic Folder Structure

Please check out the code from `OpenAnnotateVideo/trunk/code/`.
