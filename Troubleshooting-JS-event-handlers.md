Starting from version 2.1.0 this node allows you to apply custom Javascript event handlers.  The Javascript code which you have specified, will be executed in the dashboard browser session, as soon as the specified event occurs.

This page offers some tips and tricks, to start troubleshooting when your custom Javascript event handler code doesn't behave like you expect.

:warning: Of course some Javascript knowledge is required, to avoid too much of troubles!  When you are not able to solve your problem using the steps below, it is advised to create a new post on the Node-RED [forum](https://discourse.nodered.org/) so people from the community can help you.  Please ***don't*** post questions about your custom Javascript code as an issue in this repository!

## Show browser events on the server

When it looks like your Javascript code is not executed at all, you can do a quick check whether the event occurs:

![image](https://user-images.githubusercontent.com/14224149/98601120-e0879c80-22de-11eb-8c5f-381891a081a4.png)

When that checkbox is checked, a entry will appear in the Debug sidebar for every event that will be triggered:

![image](https://user-images.githubusercontent.com/14224149/98601227-08770000-22df-11eb-8373-4083a6fce5b6.png)

If no event is displayed when you expect it, there must be something wrong with your CSS selector...

## Syntax errors in injected Javascript code

When the Javascript code contains syntax errors, those errors can easily be tracked down.
For example we inject javascript code where a `;` has been forgotten between the two statements: 
```
"var x=1 var y=2;"
```

This syntax error will be displayed in the browser console log, as soon as you trigger the event in the dashboard (i.e. as soon as the javascript code is executed).  However the browser console log is not always easily accessible (e.g. on Android phones).  That can easily be solved by activating *"Show browser events on the server"* option (in the 'Settings' tabsheet), because then the syntax error will also be displayed in the Debug sidebar of the flow editor:

![image](https://user-images.githubusercontent.com/14224149/98600695-4889b300-22de-11eb-9c14-6bd928a46d24.png)

## Debug the JS code

When your code is executed but it behaves incorrectly, it might be very difficult to figure out what you have done wrong.  To avoid a lot of trial and error iterations, you might also start debugging your code.  

Note that your entire code snippet will be executed by the browser as one single block of text.  So you cannot step through it line by line, like in a normal debugging session.  As a workaround we will pause the debugger just before the event handler will be executed, and then execute some code snippets manually in the Developer tools console.  That way you hopefully can find why your code doesn't work correctly.

Below is explained how to accomplish this in e.g. a Chrome browser:

1. Enable JS debugging in the "Settings" tabsheet:

   ![image](https://user-images.githubusercontent.com/14224149/98808750-f1d6c300-241c-11eb-9060-abe11ae24b7f.png)

2. Open the developer tools for your browser.  For example for Chrome like this:

   ![image](https://user-images.githubusercontent.com/14224149/98782545-7531ed80-23f8-11eb-93ce-68bdab9bb9c2.png)

3. Do you stuff in the SVG in the dashboard, and once your event is triggered the browser's debugger will pause here automatically:

   ![image](https://user-images.githubusercontent.com/14224149/98809014-45491100-241d-11eb-924d-6f122065190a.png)

4. Now you can show variables, and execute pieces of your Javascript code (which is inside the `userData.sourceCode` variable) one by one (to figure out where stuff goes wrong).  In the following animation it is demonstrated how to execute specified statements of your code in the browser console tabsheet:

   ![chrome_debug_js](https://user-images.githubusercontent.com/14224149/98782672-b32f1180-23f8-11eb-9fe2-9a03a28aa4c2.gif)