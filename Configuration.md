## app.config.json

The `app.config.json` file located at the root of the project, includes all the current available configurations and has some values by default. We've created this file as a convenience for managing app specific settings, however, we fallback to checking for environment variables if any of the values in this file are empty strings, or removed.

Environment variables for each of these are prepended with `NEXT_PUBLIC_` (required in Next.js for these environment variables to be exposed to the front-end code), and are also formatted by upper casing the app.config object path and replacing periods with underscores. For example, `apiUrl` becomes `NEXT_PUBLIC_APIURL`. Nested objects like `search.title` become `NEXT_PUBLIC_SEARCH_TITLE`.

```json
{
  "apiUrl": "http://localhost:3001",
  "brandName": "Your Community Resources",
  "homeUrl": "",
  "publicUrl": "http://localhost:3000",
  "feedbackUrl": "",
  "contactEmail": "johndoe@connect211.com",
  "contactNumber": "",
  "meta": {
    "description": "You community resource data is unique, but the best way to find answers is remarkably similar in all cases. By following best practices for searching, we deliver a great experience for your users, and super quick setup time."
  },
  "search": {
    "title": "How can I help?",
    "label": "Search resources in your community",
    "subtitle": "Not finding what you're looking for?",
    "subtitleUrlText": "Contact Us!",
    "subtitleUrl": "#"
  },
  "alertSearch": {
    "text": "It's hot out! Click here to find cooling centers near you:",
    "buttonText": "Find cooling centers",
    "url": "#"
  },
  "services": {
    "auth": {
      "cognito": {
        "region": "",
        "userPoolId": "",
        "clientId": ""
      }
    },
    "map": {
      "google": {
        "apiKey": ""
      },
      "center": {
        "lat": "47.751076",
        "lon": "-120.740135"
      }
    }
  },
  "theme": {
    "baseFontSize": "17px",
    "primaryColor": "#005191",
    "primaryMediumColor": "#3E7BAB",
    "primaryLightColor": "#BBCFDF",
    "secondaryColor": "#FFB351",
    "secondaryMediumColor": "#FDC47B",
    "secondaryLightColor": "#FBE8CF",
    "errorColor": "#DA291C",
    "successColor": "#00C48C",
    "borderRadius": "8px"
  }
}
```

### apiUrl

This is the URL where you are hosting [open-resource-api](https://github.com/211-Connect/open-resource-api). It is formatted as `https://www.your-api.com`. Do not include a trailing slash.

### brandName

This is your company name/branding for the web application.

### homeUrl

This is the URL for a `Back to home` link that appears in the navigation bar. It is hidden if no url is provided. This has been used by us primarily to link back a website homepage. For example, this app may be on `search.your-website.com`, but you want people to easily be able to navigate back to `your-website.com`.

### publicUrl

This is formatted the same as the apiUrl, however this URL is used for the open graph image url. This would be the base address of where this application is hosted (i.e. https://search.your-website.com).

### feedbackUrl

For our deployments, we generally have a button that floats on the side of the screen for users to submit feedback about the application. We don't have a feedback form built in, but instead link to a different website. You can provide a url here if you'd like to take advantage of this, or simply leave it out and it will be hidden.

### contactEmail

This email address will be used in various places around the web application. One example of this is within the auto-generated privacy policy page. This privacy policy covers the basics of the core application, however it is up to you to modify this if you make changes to the codebase.

### contactNumber

This is a stub currently and not in use. We have plans for this in the future.

### meta

All properties within the meta area are used specifically in the meta section of the header.

#### description

Currently this description is used on _most_ pages. In the future, we may add the ability to configure per-page descriptions from within the configuration. Currently, you'll need to modify the page headers directly.


### search

The properties here affect the configuration for the search area on the home page.

#### title

This is the title displayed above the main search input.

#### label

This is the label for the main search input.

#### subtitle

This is the subtitle that goes below the location input.

#### subtitleUrlText

This is an optional text/url that goes at the end of the subtitle.

#### subtitleUrl

This is the an optional url for the subtitleUrlText.

### alertSearch

These properties are used for the alert container that shows below the search box on the home page. If these properties are left blank, this container will be hidden.

#### text

This is the text to be displayed in the alert.

#### buttonText

This is the text to be displayed on the button that follows the alert's text.

#### url

This is the URL where the button will take you when clicked on.

### services

Configurations for different services that we use under the hood go in this section.

#### auth

We are considering alternative authentication solutions in the future, or potentially supporting multiples depending on your chosen one. At this time, however, we only support AWS Cognito.

##### cognito

All AWS Cognito related configurations go here.

###### region

This is the region where your Cognito user pool is located (i.e us-west-2, us-east-1).

###### userPoolId

This is your user pool id. This can be found on the main screen of your Cognito user pool, near the top of the page.

###### clientId

This is your app client id. This can be found under the app clients section and should be one of the only values shown to you.

#### map

We currently use Google Maps as well as their places and geocoding apis. We are considering making a full switch to other more affordable providers, or potentially supporting multiple providers out of the box. For now, all Google Map related configurations are here.

##### google

Google Maps related configurations.

###### apiKey

This is your front-end api key provided for Google Maps and geocoding.

##### center

This is the default center for your map. This is a fallback to keep the map centered on a specific area (i.e. the state of California, Oregon, etc). We also use this to prioritize auto-suggestion of locations nearest to you.

##### lat

Latitude

##### lon

Longitude

### theme

We provide very basic theming out of the box so that you can brand the interface with your own colors, font sizes, and border radius.

#### baseFontSize

This is the base font size used for the HTML element.

#### primaryColor

The primary color used throughout the application.

#### primaryMediumColor

The medium variant of the primary color.

#### primaryLightColor

The light variant of the primary color.

#### secondaryColor

The secondary color used throughout the application.

#### secondaryMediumColor

The medium variant of the secondary color.

#### secondaryLightColor

The light variant of the secondary color.

#### errorColor

The error color used throughout the application. Generally this is some shade of red.

#### successColor

The success color used through the application. Generally this is some shade of green.

#### borderRadius

The border radius to be used on inputs, boxes, buttons, etc.

## Assets

Within the public folder, located at the root of the project are the images needed for the application. The primary ones that you should replace to add your own branding are the following.

* hero.jpg

  * This is the main hero image that displays on the home page behind the search box.

* logo.png

  * This is your logo/branding that will be displayed on the left of the navigation bar.

* favicon.ico

  * This is your favicon that is displayed in your browser's tab and in various other places around the web.

* pin.svg

  * This is the map pin used on the Google Map component. You can replace this with your own map pin, or modify the existing one to use your branding/colors.

## Search Suggestions

Located in the `data` folder is a `suggestions.json` file. This file is used for providing the default suggestions that a user sees when they click on the search box. The fields required for each suggestion are the following:

### objectID

This is a unique identifier for the given suggestion. There isn't anything special about this, other than it needs to be unique across all your suggestions. In the case of the default suggestions we provide, we just use a v4 UUID.

### term

This is the text that will show for this suggestion within the dropdown list.

### taxonomies

This is a comma delimited list of taxonomies to be used for this search.

## Categories

The categories that you see on the home page come from the `categories.json` file that is located in the `data` folder. The format you see is the required format for all of your categories.

### categoryName

This is the title displayed for the categories

### categoryImage

This is the url for the image to be used for the category. In our example, we have them formatted as `/training.svg` which will fetch the image from the public folder within our application.

### categories

This is an array of categories that will be listed under the category name. They have two required fields.

#### name

This is the text displayed

#### id

This is the taxonomy (or comma delimited list of taxonomies) used to build the URL for where the category will take you when clicked on.