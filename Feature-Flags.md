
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

&nbsp;&nbsp;&nbsp;&nbsp; **STEP 1: Login to AWS Amplify**
<br><br>

&nbsp;&nbsp;&nbsp;&nbsp;  **STEP 2: Select the environment**\
&nbsp;&nbsp;&nbsp;&nbsp;  ****Select **LearningResource-Production** or **LearningResources-Staging** depending on which environment you which to toggle a feature for.\
&nbsp;&nbsp;&nbsp;&nbsp;  - Then click **Management console** within _AWSAdministratorAccess_
<br><br>

&nbsp;&nbsp;&nbsp;&nbsp;  **STEP 3: Go to Amplify**\
&nbsp;&nbsp;&nbsp;&nbsp;  - Click **Amplify** (located near top left of window)

<br><br>

&nbsp;&nbsp;&nbsp;&nbsp; **STEP 4: Select the App**\
&nbsp;&nbsp;&nbsp;&nbsp; - Think of the app as the domain you want to toggle a feature for\
&nbsp;&nbsp;&nbsp;&nbsp; <img width="506" alt="Screenshot 2023-01-26 at 10 38 48 AM" src="https://user-images.githubusercontent.com/11035629/214879542-1b349b1c-5221-49c9-bcd8-e5b4af23bcaa.png">
<br><br>

&nbsp;&nbsp; **STEP 5: Manage Environment Variables**
* &nbsp;&nbsp; Click **Environment variables** (located in left menu)
* &nbsp;&nbsp; Then, click **Manage variables** button (located top right)\
&nbsp;&nbsp; <img width="526" alt="Screenshot 2023-01-26 at 10 42 06 AM" src="https://user-images.githubusercontent.com/11035629/214882361-727b9c81-f3e6-4248-93a7-d0eb81e2e7e8.png">

&nbsp;&nbsp;&nbsp;&nbsp; **STEP 6: Toggle Feature**\
&nbsp;&nbsp;&nbsp;&nbsp; - Find the feature you want to toggle. _Features follow the naming convention of_ '`F_[FEATURE_NAME]`'\
&nbsp;&nbsp;&nbsp;&nbsp; - Type in the value input to toggle the feature on or off.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - **true** | **1** | **{"isEnabled":true} ** will turn the feature on\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - **false** | **0** | `**{"isEnabled:false"}**` will turn the feature off\







<br>

# For Developers

## How to create a new feature flag?