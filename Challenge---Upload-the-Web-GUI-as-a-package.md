# Problem
While the ESP8266 is an amazing device, it is still limited in storage and memory.  While we can stream files from the SPIFFS filesystem, when we upload, we can only upload a filesystem image or a single file at a time via a web form.

This presents a couple of issues:
* The tool is not very user friendly.
* The upload is a binary image, which will erase the sPIFFS area including the config.json and our data log files.
    * We can work around this by uploading single files OTA, but that gets clunky as the number of files in the website increases (also very error prone)
    * We could also work around this by downloading the config.json and logs, having the end user add those files to the SPIFFS Image and then uploading the whole image (Super Clunky)

# Proposed solution
It is simple, right? just upload a zip file!
Unfortunately no.

Again, back to the limitations of the ESP8266. Long story short, there is not enough memory to unpack a zip file or any similar archive.

# Idea!
What if we leverage an AJAX script to unpack a package client side and then feed the files one-at-a time into the webserver?

# Brainstorming

The package will have a very straightforward format, since SPIFFS doesn't support deep directory structures.

`/`
`/index.html`
`/html`
`/html/foo.html`
`/html/bar.html`
`/scripts`
`/scripts/foo2.js`
`/scripts/foo3.js`
`/img`
`/img/bar2.jpg`

When uploaded root will become root of the SPIFFS filesystem which will look like this

`/`
`/config.json`
`/logs/`
`/logs/20191004-00.log`
`/logs/20191003-00.log`
`/logs/20191004-01.log`
`/index.html`
`/html/`
`/html/foo.html`
`/html/bar.html`
`/scripts`
`/scripts/foo2.js`
`/scripts/foo3.js`
`/img/`
`/img/bar2.jpg`

  