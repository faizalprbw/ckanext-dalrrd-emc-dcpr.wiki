We can use this documentation ([Search Engine Optimization (SEO) Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide?visit_id=638091884326648544-116172533&rd=1)) as a reference in implementing SEO

### Title tags
`A <title> element tells both users and search engines what the topic of a particular page is. `
`Place the <title> element within the <head> element of the HTML document, and create unique title text for each page on your site.`

This approach is already implemented by looking at the page sources here and title also displayed above on the browser tabs
We can configure this title on ckan [settings.ini file](https://github.com/kartoza/ckanext-dalrrd-emc-dcpr/blob/development/docker/ckan-dev-settings.ini).

![image](https://user-images.githubusercontent.com/7609337/212278909-b222f0e7-bb1e-4478-976f-c534b5194e06.png)

### Meta Tags
`A page's meta description tag gives Google and other search engines a summary of what the page is about. A page's title may be a few words or a phrase, whereas a page's meta description tag might be a sentence or two or even a short paragraph.`

This approach already implemented by looking at the page sources here
There are some examples of meta tags that can be initialized such as :
- title (this title must be similar to title tag above)
- author (Define the author of the page)
- description (Description should be unique and contain primary keyword)
- keywords (A series of keywords relevant to the page)
- charset (Define character set, by default this metatags is handled by ckan)
- viewport (tell the browser how to adjust the content, page dimension, and scaling, by default this metatags is handled by ckan)

We can configure these metatags on ckan [settings.ini](https://github.com/kartoza/ckanext-dalrrd-emc-dcpr/blob/development/docker/ckan-dev-settings.ini) file so that element can be noticeable by google search. 


![image](https://user-images.githubusercontent.com/7609337/212279968-d911650f-9fc4-4b7f-b80e-59f8428d9fa7.png)


### URL 
`Search engines need a unique URL per piece of content to be able to crawl and index that content, and to refer users to it. `
`Different content (for example, different products in a shop) as well as modified content (for example, translations or regional variations) need to use separate URLs in order to be shown in search appropriately.`

When creating a dataset, we are asked to specify a "Field identifier" and this is required. By default it will identify as our dataset name.
As a result, our dataset can be access on url with "Field identifier" specified
This workflow is an implementation of SEO based on URLs that can be noticeable by Google search.

Example:
![image](https://user-images.githubusercontent.com/7609337/212280574-89b0caee-03bc-42b7-8d27-5dfb393942a8.png)

The url will be like this:

https://catalogue-staging.sasdi.gov.za/dataset/xml-staging-site-upload-2

### HTML Images
`Use HTML image ( <img> or <picture> elements) elements to embed images in your content.`
`Use the alt attribute. Provide a descriptive filename and alt attribute description for images`

When creating a dataset, we are asked to specify a "Metadata record thumbnail" this thumbnail will be displayed using <img> tags that contains alt attribute.
Alt attribute will be based on "Abstract" input which is describing the metadata record.

![image](https://user-images.githubusercontent.com/7609337/212281399-d73799bb-db92-4633-87df-36f9241be3f8.png)

![image](https://user-images.githubusercontent.com/7609337/212281491-7e6a7e93-e172-4fe5-9839-6b78bd7ad58f.png)

### HTML Heading
`Use heading tags to emphasize important text`
`Use meaningful headings to indicate important topics, and help create a hierarchical structure for your content, making it easier for users to navigate through your document.`

As we can see on the metadata record page and also another page, The name or title of dataset will be inserted in the heading (h2)
![image](https://user-images.githubusercontent.com/7609337/212281735-9f68670e-7f5a-4016-9b5a-f0970c06e710.png)

### Mobile-friendly
`Most people are searching on Google using a mobile device. `

EMC design was already responsive since it was developed using Bootstrap [see](https://docs.ckan.org/en/2.9/theming/index.html).

![image](https://user-images.githubusercontent.com/7609337/212282185-07785605-22c9-4271-95f9-8bb4ef48b722.png)



