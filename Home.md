## Table of Contents
1. [Upfront Information](#upfront-information)
   1. [The OLI Content Package](#the-oli-content-package)
   1. [The OLI Workbook Page](#the-oli-workbook-page)
   1. [The Activity Files](#the-activity-files)
1. [Step by Step Example of a fragment Activity](#step-by-step-example-of-a-fragment)
1. [Step by Step Example of an IFrame Activity](#step-by-step-example-of-an-iframe)
1. [Adding Logging](#adding-logging)
1. [API](#api)
1. [Useful Links](#useful-links)

## Upfront Information

To get started creating a new embedded activity (also sometimes called a custom activity) you will need to things: knowledge as to how OLI loads and manages learning content and our client-side JavaScript API. We'll discuss each in turn and we will do it in more or less as a recipe so that you can read through this document and end up with the learning activity you want.

### The OLI Content Package

To get started we will have to explain how your activity is situated within the broader structure of an OLI content package. A content package is what the OLI course builder uses to create and deploy a new course. It is a folder that holds all the files and information needed to build a full course. 

Most content developers will be using an authoring environment to create this content package and reserve space where custom activities will be placed later. Your task is to obtain the content package folder and insert the activity files in the correct places and make the appropriate links in workbook pages. 

Workbook pages are what OLI is all about. A workbook page is one single page of HTML learning content. Currently all content comes in the form of XML and for every workbook page that appears in your course there will be a corresponding workbook page in your content package. 

![Content Package Layout](https://github.com/Simon-Initiative/OLIEmbeddedActivity/wiki/images/oli-content-layout.png)

Once you've created all the XML files and linked them up you are ready to test and deploy your content. We encourage you to contact us to get accounts on one of our development servers so you can try out the entire process of development, deploy and test. All in all you will be following the process workflow shown below:

![Development Process](https://github.com/Simon-Initiative/OLIEmbeddedActivity/wiki/images/oli-workflow.png)

### The OLI Workbook Page

![Development Process](https://github.com/Simon-Initiative/OLIEmbeddedActivity/wiki/images/workbookpage.png)

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE embed_activity PUBLIC "-//Carnegie Mellon University//DTD Embed 1.1//EN" "http://oli.cmu.edu/dtd/oli-embed-activity_1.0.dtd">
<embed_activity id="example_activity" width="670" height="700" >
    <title>Test 02b, Embedded Activities - (API Test)</title>
    <source>webcontent/api/oli.js</source>
    <assets>	
        <asset name="style">examples/webcontent/example.css</asset>
        <asset name="javascript">examples/webcontent/example.js</asset>
        <asset name="layout">examples/webcontent/example.html</asset>		
    </assets>
</embed_activity>
```

![Development Process](https://github.com/Simon-Initiative/OLIEmbeddedActivity/wiki/images/workbookpage-blank.png)

### The Activity Files

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE embed_activity PUBLIC "-//Carnegie Mellon University//DTD Embed 1.1//EN" "http://oli.cmu.edu/dtd/oli-embed-activity_1.0.dtd">
<embed_activity id="test02b_embeddedapi_class" width="670" height="700" >
    <title>Test 02b, Embedded Activities - (API Test)</title>
    <source>webcontent/api/oli.js</source>
    <assets>
        <asset name="questions">t02-embedded-activity/webcontent/apitest/parts.xml</asset>		
        <asset name="style">t02-embedded-activity/webcontent/apitest/qa.css</asset>
        <asset name="style">t02-embedded-activity/webcontent/apitest/jquery.json-view.css</asset>	
		<asset name="javascript">t02-embedded-activity/webcontent/apitest/apitest.js</asset>
		<asset name="javascript">t02-embedded-activity/webcontent/apitest/jquery.json-view.js</asset>
		<asset name="layout">t02-embedded-activity/webcontent/apitest/apitest.html</asset>		
    </assets>
</embed_activity>
```

## Step by Step Example of a fragment Activity

## Step by Step Example of an IFrame Activity

## Adding Logging

Ultimately the effectiveness of your custom activity can only be determined by looking at student interaction data. You're partly responsible for generating this data, although we provide a lot of convenient API methods to accomplish this. For more details, see the [[Logging]] page.

## API

Most of what you get when you use the OLI embedded activity framework is an API that allows you to operate within an information rich environment. The API allows you to obtain information about the student using your activity, but it also provides a means to log data in such a way that existing data analytics systems can easily generate reports and analyses.

# Useful Links

* [[Frequently Asked Questions|FAQ]]
* [Simon OLI JavaScript Library](https://github.com/Mindtoeye/simon-oli-javascript) the code that forms the basis for the API and library discussed in this wiki
* [CTAT](https://github.com/CMUCTAT/CTAT/wiki/) for questions and help with CTAT tutors
