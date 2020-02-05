# Introduction
The developers feel sometimes that a feature might work well, but would probably improve if more feedback could be obtained. In the same time, the developers don't want Hajk to become unstable, full of untested features.

In order to make it possible for Hajk administrators, we have introduced **experimental features**. 

## Setup
All experimental features are hidden behind one or more experimental flags. The flags are to be set in `appConfig.json`. See below for further documentation of each experimental feature.

# Features

## Download links

### Description
This feature will add a download button next to each layer in LayerSwitcher. Upon click, the download button will preform a request to the specified WMS service and try to download a KML version of the layer. Expect a request that looks something like:
`https://mydomain.com/geoserver/wms/kml?layers=myworkspace:mylayer&mode=download`

In order for this to work, your WMS service must support downloading KML for vector layers (GeoServer does this by default).

### Flags
```javascript
{boolean} experimentalDownloadLink
```

### Example
```javascript
"experimentalIntroductionEnabled": true
```

## Step-by-step guide and feature introduction (IntroJS)

### Description
For introducing new users to a web app (as well as to show off some new features), it's common to use a quick guide that shows up the first time a user enters a web app. To simplify developing those guides, frameworks such as [IntroJS](https://introjs.com/), have become popular. 

Some requirements and things to keep in mind when setting this up:
* For this feature to be useful, it is important to select correct `elements` that will be highlighted. Bear in mind that the selector uses CSS syntax.
* You don't need to specify your own steps (`experimentalIntroductionSteps`) - there are some defaults that should be good.
* If you want to specify your own steps, make sure that the array contains **at least two steps**. Otherwise you won't see any guide.

### Flags
```javascript
{boolean} experimentalIntroductionEnabled
{Array.{ element: string, intro: string }} experimentalIntroductionStepsObj
```

### Example
```javascript
  "experimentalIntroductionEnabled": true,
  "experimentalIntroductionSteps": [
    {
      "element": "header",
      "intro": "<b>Welcome!</b><br><br>Here is a first card of this nice guide."
    },
    {
      "element": "#drawerToggler",
      "intro": "And here is another element that we want to highlight."
    }
  ]
```
