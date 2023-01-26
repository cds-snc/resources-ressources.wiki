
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
<br><br>

&nbsp;&nbsp;  **STEP 2: Select the environment**\
&nbsp;&nbsp;  Select production or staging depending on which environment you which to toggle a feature for.\
&nbsp;&nbsp;  Then click **Management console**

&nbsp;&nbsp; <img width="486" alt="Screenshot 2023-01-26 at 10 31 12 AM" src="https://user-images.githubusercontent.com/11035629/214877661-c115d717-165d-4954-8d82-174fd55c3bc7.png">
<br><br>

&nbsp;&nbsp;  **STEP 3: Go to Amplify**\
&nbsp;&nbsp;  Click **Amplify** (located near top left of window)

&nbsp;&nbsp; <img width="480" alt="Screenshot 2023-01-19 at 10 47 32 AM" src="https://user-images.githubusercontent.com/11035629/213488752-50ab4105-d331-4846-b101-6469b7e3a00a.png">
<br><br>

&nbsp;&nbsp; **STEP 4: Select the App**\
&nbsp;&nbsp; Think of the app as the domain you want to toggle a feature for\
&nbsp;&nbsp; <img width="506" alt="Screenshot 2023-01-26 at 10 38 48 AM" src="https://user-images.githubusercontent.com/11035629/214879542-1b349b1c-5221-49c9-bcd8-e5b4af23bcaa.png">
<br><br>

&nbsp;&nbsp; **STEP 5: Manage Environment Variables**\
&nbsp;&nbsp; Click **Environment variables** (located in left menu)\
&nbsp;&nbsp; Then, click **Manage variables** button (located top right)\





<br>

# For Developers

## How to create a new feature flag?