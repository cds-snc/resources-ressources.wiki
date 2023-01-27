
# About

Feature flags is a software technique that enables a product team to enable or disable (aka show or hide) specific product features on-demand without the need for code modifications or new pull requests. 

<br>

# History and Decision
[:octocat: Issue: Feature flags & toggling](https://github.com/cds-snc/resources-ressources/issues/300)

[📑 Architecture Decision Record for Feature Flags](https://docs.google.com/document/d/1Er4M8WV1na6FyJoJVhqf_bGVHxQcTgdh-jFgYllS_xM/view)

Initially Learning Resources considered integrating a third-party feature flag solution called [nuxt-feature-toggle](https://www.npmjs.com/package/nuxt-feature-toggle). This solution was easy to integrate and use, however it lacked the capability to pass more customized options to flagged components. This limitation along with the other future extensibility considerations led Learning Resources to implement an in-house solution that replicates the intuitive integration / usability of the nuxt-feature-toggle but with room for future extensibility and customization.  


<br>

# For Users

## Who are the users?

  * Product/project managers
  * Developers
  * Other project administrators

<br>

## How to toggle a feature?

> **STEP 1: Login to AWS Amplify**
* Login using your single sign-on link
<br>

> **STEP 2: Select an environment**
* Select **LearningResource-Production** or **LearningResources-Staging** depending on which environment you which to toggle a feature for.
* Then click **Management console** within _AWSAdministratorAccess_
<br>


> **STEP 3: Go to Amplify**
* Click **AWS Amplify** \
_If you don't see AWS Amplify, search for it in the search bar_
<br>

> **STEP 4: Select an app**
* Think of the app as the domain you want to toggle a feature for\
_For example, for our staging website select **Learning Resources (Staging)**_
<br>

> **STEP 5: Manage Environment Variables**
* Click **Environment variables** (located in left menu)
* Then, click **Manage variables** (located top right)\
&nbsp;&nbsp; <img width="526" alt="Screenshot 2023-01-26 at 10 42 06 AM" src="https://user-images.githubusercontent.com/11035629/214882361-727b9c81-f3e6-4248-93a7-d0eb81e2e7e8.png">
<br><br>

> **STEP 6: Toggle Feature**
* Find the [feature](https://docs.google.com/document/d/1SGSHOOLxUVJj34L1dUdUWEc6F_SLWPIv_4Uml2l5aRM/edit#heading=h.dsqce2ptx2hv) you want to toggle. _Features follow the naming convention of_ '`F_[FEATURE_NAME]`'
* Enter a valid value into the input box to toggle the feature on or off.\
&nbsp;&nbsp;&nbsp;&nbsp; - `true` | `1` | `{"isEnabled":true}` will turn the feature on\
&nbsp;&nbsp;&nbsp;&nbsp; - `false` | `0` | `{"isEnabled":false}` will turn the feature off\
&nbsp;&nbsp;&nbsp;&nbsp; <img width="284" alt="Screenshot 2023-01-26 at 11 31 59 AM" src="https://user-images.githubusercontent.com/11035629/214893338-be1881fc-9403-4702-a365-0e9dd62cef3a.png">
* Click **Save** button, to save changes
<br><br>

> **FINAL STEP: Redeploy the app**\
&nbsp;&nbsp; Redeploy the app you just set the flags for
* Use breadcrumbs to go back to app's main page
* Click **Hosting environments**, then click **Deploy** (the green subway nav)
* Click **Redeploy this version**







<br>

# For Developers

## How to create a new feature flag?

> **STEP 1: Set feature name**
* Set feature name in the `featureNames` in **constants.js**\
Follow naming convention `F_[FEATURE_NAME]`
<br>

> **STEP 2: Add feature to Nuxt ConfigRuntime**
* Add feature name to `features` under `publicRuntimeConfig` in **nuxt.config.js** \
Example: 
`
features: {
  [featureNames.F_MY_FEATURE]: process.env.F_MY_FEATURE\
}
`
<br>

> **STEP 3: Add feature to Amplify environment variables**
* Add the variable to both staging _and_ production environments\
_The variable name should be the same as the one you defined in code_
<br>

> **FINAL STEP: Wrap your feature in a feature tag**
* Wrap your component or html with `<feature></feature>`\
Example: `<feature :name=F_MY_FEATURE><featureComponent/></feature>`\
_Now your feature is ready to be toggled in AWS Amplify_
