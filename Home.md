## Status

- [x] ~~removing CHROME warning popups for various undefined mime-types~~
- [x] ~~currently only as a prototype stage but the proof of concept has been validated and many features have been put in the options page~~.
- :skull: ~~SUN MHP technology has been put aside as it will need to have a JVM installed with its associated plugin
  (a mess to install and moreover this technology is now replaced by the brand new one called HbbTV)
  I know [GINGA](https://en.wikipedia.org/wiki/Ginga_(middleware) is MHP based and still present in South America but for how long ...~~
- [x] A dedicated tab is added in the [Web Inspector](https://developer.chrome.com/devtools) for user debugging purpose
- :vhs: **MP4 Transport Stream** video (without DRM) is supported using an external library:
  * ~~Integration of [Dash.JS](https://github.com/Dash-Industry-Forum/dash.js) library handling Mpeg-DASH.~~
  * ~~Chrome V55+ can handle HEVC with HTML5 video tag but it need [to be recompiled](https://lexxai.blogspot.fr/2016/09/chromium-ubuntu-x265-hevc.html) with a proper FFmpeg~~
  * will have to investigate :mag:  [upipe](https://github.com/cmassiot/upipe/tree/master/examples/chrome/player_chrome) Chrome NaCl rendering plugin or VLC v3 Asm.js release
- :satellite: **DVB-SI/PSI** tables (such as EIT & AIT) extraction inside MPEG-TS files, will be handle by an external application (using Asm.js or WebAssembly or NodeJS)
- :scissors: ~~OIPF technology will not be fully implemented (only the HbbTV subset will be done)~~
- **HbbTV V2.0** might be present (with an exposed WebSocket server) when V1.5 implementation will be done
  * for the meantime, look at [node-hbbtv](https://github.com/fraunhoferfokus/node-hbbtv) from the well-known Fraunhofer
- [ ] CI+ HbbTV implementation is hereby emulated with a default code (can be customized)

## Installation (development mode)

Under CHROME or OPERA browser, you can enter this URL:
```
chrome://extensions/
```
where you have a "developer mode" button which can provide a way to upload a ZIP archive.
1. First you have to rename the manifest_chrome.json to manifest.json
2. You need to create a ZIP archive by compressing this manifest.json file with current project directories.  
3. To upload this archive, you have a button option called "Load unpacked extension".


## Detection and usage

In order to automatically activate the extension on an given web page, you need to follow
standard implementation as seen for example on SAMSUNG iDTV devices that are looking for
this HTTP header field:
```
Content-Type: application/vnd.hbbtv.xhtml+xml
```
This HTTP header response is coming from **the server side** where the page is hosted as you can see with such UNIX command:
```
curl -I http://www.arte.tv/redbutton/index.html
... (HTTP headers)
```

You can also add a defined META tag inside your page:

| Technology    | META tag |
| ------------- |:----------------:|
| *HbbTV*       | &lt;meta http-equiv="content-type" content="application/vnd.hbbtv.xhtml+xml; charset=UTF-8" /&gt; |
| *CE-HTML*     | &lt;meta http-equiv="content-type" content="application/ce-html+xml; charset=UTF-8" /&gt; |

and sometime with the addition of a given DOCTYPE:

| Technology    | DOCTYPE tag |
| ------------- |:------------------:|
| *HbbTV*       | &lt;!DOCTYPE html PUBLIC "-//HbbTV//1.1.1//EN" "http://www.hbbtv.org/dtd/HbbTV-1.1.1.dtd" &gt; |
| *BML*         | &lt;!DOCTYPE BML PUBLIC "+//ARIB STD-B24:1999//DTD BML Document//JA" "http://www.arib.or.jp/B24/DTD/BML_1_0.dtd" &gt; |

In other cases, you can also manually click on the extension icon inside the browser's bar to show a popup then by clicking on a power icon button, you can force the page to be interpreted as an Hybrid iTV page. (this action is saved in local storage for further visits)
