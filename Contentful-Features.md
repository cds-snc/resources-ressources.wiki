# Contentful Previews

Contentful previews enable work in progress on Contentful to be rendered on a dedicated preview environment without the need for content to be in the published stage and shown in the staging environment.

## Accessing the preview environment
The preview environment is currently accessible through
- **EN** - https://preview.resources.cdssandbox.xyz/
- **FR** - https://preview.ressources.cdssandbox.xyz/

You will need a username and password to access the preview environment. You can find this information in our LastPass under `Shared-LearningResources`

## History
:octocat: Issue: [Implement Contentful previews](https://github.com/cds-snc/resources-ressources/issues/230)

We have been using [Contentful](https://www.contentful.com/) to manage our content. It provides us with an API so developers can design the website and pull the content as necessary. A downside to having the content delivered via API is that content designers are unable to preview their content changes and see how it works with the website without first having to publish.

Contentful does provide a few ways to view unpublished content-- one of the simplest ways is through their [preview API](https://www.contentful.com/help/setup-content-preview/), a separate endpoint from their production API.


## Setup
The codebase now has the ability to show Contentful work in progress on a live preview environment. To set this up, we rely on an environment variable called `PREVIEW_ENV` to be set to true. Once this is set, you will have to make sure that the access tokens for the preview environment are set as well, as they will be needed to query the Contentful preview API.

```bash
PREVIEW_ENV=true
contentful_cpa_access_token=<preview access token>
```

## How it works
You still need the regular, production Contentful access token to be set as this is needed during build. When `nuxt generate` is run, it pulls the published content to generate the static files.

Once your webserver is running, hitting the website will show you published data unless:
1. You have a `preview` as a subdomain in your URL (e.g. http://en.preview.learning-resources:3000/)
2. You are querying for `preview` in your query parameters (e.g. http://en.learning-resources:3000/topic/accessibility?preview=true)

```bash
npm run generate
npm run start
```



### FAQ
**Can I see UI and other frontend updates in Preview?**


# Adding images into content (embedded images)
**_WIP (Work in progress)_**

![Screenshot 2023-04-04 at 9 52 46 AM](https://user-images.githubusercontent.com/916044/229862940-000a5972-9970-49d9-a47a-0dd3b55deff1.png)

![Screenshot 2023-04-04 at 9 52 59 AM](https://user-images.githubusercontent.com/916044/229862945-b119076b-69b1-4012-a384-5f43b328ad87.png)

![Screenshot 2023-04-04 at 9 53 17 AM](https://user-images.githubusercontent.com/916044/229862957-1a0f421b-a658-430f-ab98-e16d944c6ef7.png)

![Screenshot 2023-04-04 at 9 53 54 AM](https://user-images.githubusercontent.com/916044/229862969-ef8cfb98-2544-467e-b837-96e6c131bf08.png)

.....
