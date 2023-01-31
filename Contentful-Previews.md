# Contentful Previews

Contentful previews enable work in progress on Contentful to be rendered on a dedicated preview environment without the need for content to be in the published stage and shown in the staging environment.


## History
:octocat: Issue: [Implement contentful previews](https://github.com/cds-snc/resources-ressources/issues/230)

We have been using [Contentful](https://www.contentful.com/) to manage our content. It provides us with an API so developers can design the website and pull the content as necessary. A downside to having the content delivered via API is that content designers are unable to preview their content changes and see how it works with the website without first having to publish.

Contentful does provide a few ways to view unpublished content-- one of the simplest ways is through their [preview API](https://www.contentful.com/help/setup-content-preview/), a separate endpoint from their production API.


## Setup
The codebase now has the ability to show contentful work in progress on a live preview environment. To set this up, we rely on an environment variable called `PREVIEW_ENV` to be set to true. Once this is set, you will have to make sure that the access tokens for the preview environment as set as well, as they will be needed to query the contentful preview API.

```bash
PREVIEW_ENV=true
contentful_cpa_access_token=<preview access token>
```


### FAQ
**Can I see UI and other frontend updates in Preview?**