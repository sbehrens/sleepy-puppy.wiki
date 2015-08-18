#Tutorial
This section will describe how Sleepy Puppy is organized, as well as walk through a few use cases on ways you can leverage Sleepy Puppy into your penetration testing methodology.

This tutorial does not demonstrate a delayed xss payload propagating through internal systems, but does provide you with the tools/techniques to use those payloads in your own applications.  For testing internal systems, it is suggested to consider data elements which may propagate to other applications.  Some examples may include:

* First name/last name
* User-agent strings
* Chat systems

This tutorial assumes you have already deployed Sleepy Puppy, have configured either SES or SMTP email, and have confirmed successful authentication to the web UI.  For more information, visit the [setup guide](https://github.com/sbehrens/sleepy-puppy/wiki/Setup).  

##How Cross-site Scripting Collection Works
After a Payload is generated, the attacker injects the payload into the application. When the script containing the Payload is loaded in in that application or another application (delayed) the following events occur:

The JavaScript file(s) associated with that Payload are retrieved from the server.  The Payload is identified by  passing the u parameter which contains a unique identifier used to link the Payload with the capture. Each JavaScript fires based on the order which they were chained together. By default, only one Javascript runs which collects metadata and a screenshot where the Payload fired.  The server also replaces associated variables and hostnames within the JavaScript file.  If you decide to write your own JavaScripts you can leverage the following Jinja2 templates which will automatically be filled in when the JavaScript is loaded:

* {{payload}} this is a required field if your JavaScript contains callbacks.  This let's Sleepy Puppy make an association between the Capture data and the Payload.  
* {{hostname}} 
* {{callback_protocol}}

##How The Default JavaScript Cross-site Scripting Collection Works
For most use cases, no customization of JavaScripts is required.  All Payloads that ship with Sleepy Puppy will use the Default JavaScript unless explicitly customized. The Default Javascript performs the following actions when rendered:

1. Javascript Loader loads Jquery 
2. Javascript loader makes a request to /api/javascript_loader/{{payload}} where payload is the associated Payload ID.
3. javascript_loader API returns the Default Javascript and loader executes that JavaScript.  

4. Default JavaScript loads the HTML2Canvas framework

5. Script POSTS to /callbacks and includes:

* URI, Referrer, Cookies, User Agent, DOM, Screenshot ID, Payload Callback

6. Script POSTS to /up and includes a screenshot of the capture stored in binary PNG format.

## Create Your assessment
Let's start by creating a new assessment. An assessment helps keep your work organized, as well as limit the scope of email notifications when one of your payloads fire.

![](http://i.imgur.com/VC0VFVe.png)

We will create an Assessment titled "XSS Game", which will include [The XSS Challenge](http://xss-quiz.int21h.jp/) web application.  

## Configure Email Notifications
Let's add your user account to this assessment to receive email notifications.  Any time a payload fires that is associated with the assessment, we will receive an email notification and can investigate further in the UI.

Navigate to the User table, click edit on your username, and add the assessment to your account.

![](http://i.imgur.com/VC0VFVe.png)

## Create A New Payload
We can begin by creating a payload which we will use when testing the "XSS Challenge" web application.  If you have followed the Setup guide, you will have already created some example payloads by running:

```
python manage.py
```

Let's go ahead and edit an example payload for use.  We can provide the URL we are using for the payload, the method (POST or GET), parameter (we have left this blank as we may use it on multiple pages/parameters, notes, and finally associate the XSS Game assessment with the payload.  Associating the assessment with the payload will ensure we will receive an email notification when the payload executes.

![](http://i.snag.gy/zrDnL.jpg)

Once we click Submit, we will be redirected back to the Payload list view.  We can then copy the Payload and use it during our assessment.

##XSS Game Payload Test
Using Firefox, visit the XSS Challenge Web Application (http://xss-quiz.int21h.jp).  In the search bar, paste the Payload we created earlier.  Click Search.  

If you have the Developer console open, you will see our script get loaded and the callbacks succeed. 

![](http://i.snag.gy/P8tlZ.jpg) 

You should have now received an email notification letting you know the payload fired:

![](http://i.snag.gy/x3bCX.jpg)

##Capture UI Overview
Navigate to the Capture portion of the web application.  We can now see all the metadata we collected from the capture.  

![](http://i.snag.gy/ThdNz.jpg)

You can click view the screenshot, captured cookies, as well as DOM to investigate where the payload fired.