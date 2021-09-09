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

Test