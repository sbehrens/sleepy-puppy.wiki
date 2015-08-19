Sleepy Puppy
============
                                __
         ,                    ," x`--o
        ((                   (  | __,'
         \\~----------------' \_;/
    hjw  (   alert('yawn')      /
         /) ._______________.  )
        (( (               (( (
         ``-'               ``-'

#Overview#
##What is Sleepy Puppy?##

Sleepy Puppy is a cross-site scripting (XSS) payload management framework which simplifies the ability to capture, manage, and track XSS propagation over long periods of time. 

##Why Should I use Sleepy Puppy?##
Often when testing for client side injections (HTML/JS/etc.) security engineers are looking for where the injection occurs within the application they are testing *only*.  While this provides ample coverage for the application in scope, there is a possibility that the code engineers are injecting may be reflected back in a completely separate application.

Sleepy Puppy helps facilitate inter-application XSS testing by providing JavaScript payloads that callback to the Sleepy Puppy application. This allows tracking when/where a payload fires even if the execution is triggered by a different user, occurs in a different application, or happens long after the initial test was performed.

These payloads and the JavaScripts that define them are completely customizable, allowing you to capture only the information you need depending on your environment.

##How Does Sleepy Puppy Do It?##
Sleepy Puppy provides you with a number of payloads, JavaScripts, and captures/collectors.  Payloads are the actual XSS strings that are used to load Sleepy Puppy JavaScripts.  The JavaScripts provide a way to collect the information on the client and application where the payload was executed.  Captures and Collectors allow you to view the data you have returned from your JavaScripts.  Everything is configurable and you can create your own payloads and JavaScripts as needed.

Testers can leverage the Sleepy Puppy Assessment model, to categorize payloads and subscribe to email notifications when delayed cross-site scripting events are triggered.

The default JavaScript we use most often generates useful capture metadata including the url, DOM with payload highlighting, user-agent, cookies, referer header, and a screenshot of the application where the payload executed.  This provides the tester ample knowledge to quickly identify what the application is so they may mitigate the vulnerability quickly.  As payloads propagate throughout a network, the tester can trace what applications the payload executes in throughout the payload’s lifecycle.

Sleepy Puppy also supports email notifications for captures received for specific assessments.

Sleepy Puppy exposes an API for users who may want to develop plugins for scanners such as Burp or Zap.

[API Documentation](https://github.com/sbehrens/sleepy-puppy/wiki/API)