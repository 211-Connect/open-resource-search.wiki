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