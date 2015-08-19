Delayed XSS vulnerabilities are a variant on stored cross-site scripting vulnerabilities. They occur when the attacker input is saved by the server and displayed in another application with a different origin.  

Often when testing for client side injections (HTML/JS/etc.) security engineers are looking for where the injection occurs within the application they are testing *only*.  While this provides ample coverage for the application in scope, there is a possibility that the code engineers are injecting may be reflected back in a completely separate application.  

An example would be a signup for an eCommerce website. One can imagine a field such as "First Name" which gets reflected back throughout the eCommerce website. But what about the helpdesk application when a user has a question? We can imagine that first name field may get reflected back out in the helpdesk application, and that this could be done in an unsafe way that is vulnerable to cross-site scripting.

![](http://i.imgur.com/Tbvy53C.png)

Delayed cross-site scripting allows you to test a deeper scope and breadth of the 'data' flow within an endpoint.