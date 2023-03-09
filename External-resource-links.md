# About

An external resource link is a UI component that points to a webpage on another website. \
<img width="350" alt="Screenshot 2023-03-08 at 6 42 18 PM" src="https://user-images.githubusercontent.com/11035629/223877930-9bada188-c716-40a6-b94f-02d7314ea32e.png">

**Purpose**

* To be able to share / link to external resources
* To be able to communicate and set expectations for the user that an interaction with the link will leave the website
<br>

**Current use case**
* Present "Examples from our work"
* Link to CDS blog posts and government documentation
<br>

**Possible future use case**
* Link to documents and slides (e.g. Google Docs)
<br>

**External resource links vs Related resources**
* External resources links (a.k.a. "Examples of our work") have a metaphoric child-parent relationship with a resource. 
* Related resources have a metaphoric sibling-sibling with a resource.

<img width="500" alt="Screenshot 2023-03-03 at 3 19 27 PM (1)" src="https://user-images.githubusercontent.com/11035629/223873175-10cb9b8a-37c9-4b65-9e5d-b65828728d89.png">\
_Fig. resource relation model (source: Anik Brazeau)_
<br>


# For designers
## How to: Create an external resource link

> **STEP 1: Go to Content tab**\
> in Contentful
* Click **Content**, located in the nav bar
<br>

> **STEP 2: Add External Resource**\
> on Content page
* Click **Add Entry**
* Scroll, then select **External Resource**
* Fill out the fields
<br>

> **FINAL STEP: Save changes**\
> in Editor view
* Click **Publish** to save or click back arrow to save as draft
<br>

## How to: Add an external resource link to a resource
> **STEP 1: Go to the resource you want to add the link to**\
> on Content page
* Search or filter to find resource
<br>

> **STEP 2: Add External Resource to resource**\
> on resource's Editor page
* Scroll to find **External Resources** field
* Click **Add existing content**
<br>

> **FINAL STEP: Save changes**
* Click **Publish changes** to save

<br>

## Component mocks
View the [design mocks](https://www.figma.com/file/AVmCvoB3Xg7tX5iRDdPNC2/Alpha-II?node-id=482%3A528&t=QYvDABFYJETuZNBa-0) in Figma\
<br>

# For developers
## Component file
[ExternalResourceListItem.vue](https://github.com/cds-snc/resources-ressources/blob/staging/app/components/list-items/ExternalResourceListItem.vue) 
