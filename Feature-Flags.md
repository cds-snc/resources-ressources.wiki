
# About

Feature flags is a software tool that enables a product team to enable or disable (aka show or hide) specific product features on-demand without the need for code modifications or new pull requests. 

<br>

# History
Initially Learning Resources considered integrating a third-party feature flag solution called [nuxt-feature-toggle](https://www.npmjs.com/package/nuxt-feature-toggle). This solution was easy to integrate and use, however it lacked the capability to pass more customized options to flagged components. This limitation along with the other future extensibility considerations led Learning Resources to implement an in-house solution that replicates the intuitive integration / usability of the nuxt-feature-toggle but with room for future extensibility and customization.  


<br>

# For Users

<br>

> ## Who are the users?

  * Product/project managers
  * Developers
  * Other project administrators

<br><br>

> ## How to toggle a feature?

&nbsp;&nbsp; **STEP 1: Login to AWS Amplify**

&nbsp;&nbsp;  **STEP 2: Select the environment**\
&nbsp;&nbsp;  Select production or staging depending on which environment you which to toggle a feature for.\
&nbsp;&nbsp;  Click the environment, then click **Management console**

&nbsp;&nbsp;  <img width="489" alt="Screenshot 2023-01-19 at 10 38 59 AM" src="https://user-images.githubusercontent.com/11035629/213486761-248104fa-606c-4f0d-86be-e42723bfcd15.png">

&nbsp;&nbsp;  **STEP 3: Go to Amplify**\
&nbsp;&nbsp;  Click **Amplify** (located near top left of window)

&nbsp;&nbsp; <img width="480" alt="Screenshot 2023-01-19 at 10 47 32 AM" src="https://user-images.githubusercontent.com/11035629/213488752-50ab4105-d331-4846-b101-6469b7e3a00a.png">




<br>

# For Developers

## How to create a new feature flag?