Welcome to the Applozic-Web-Plugin wiki!

# Applozic messaging jQuery plugin

Integrate messaging plugin into your web application.

A small jQuery plugin for integrating messaging into your web page to directly send and receive messages to other users via Applozic messaging platform and also to see your latest conversations.





Add Applozic messaging plugin into your web application :


    

Step 1: Register at http://www.applozic.com/ to get the application key.


Step 2: For the standard user interface, add the following Applozic messaging plugin script file before `</head>` into your web page:


    <script type="text/javascript" >(function(d, m){var s, h; s = document.createElement("script");s.type = "text/javascript";s.async=true;s.src="https://applozic.appspot.com/sidebox.app";h=document.getElementsByTagName('head')[0];h.appendChild(s);window.applozic=m;m.init=function(t){m._globals=t;}})(document, window.applozic || {});</script>

Step 3: Copy and paste below script before `</body>` to initialize plugin:


    <script type="text/javascript" >window.applozic.init({userId: 'user id', appId: 'application key', contactDisplayName: contactName, contactDisplayImage: contactImageSrc, desktopNotification: true});</script>



Step 4: Replace the following parameters in script:



    userId: 'User Unique id',                 // required
    appId: 'Your application key'             // required
    contactDisplayName: 'Callback function to retrieve contact name by userId, function should receive one parameter as userId'        // optional
    contactDisplayImage: 'Callback function for retrieve image src of contact by userId, function should receive one parameter as userId'     // optional
    




For the customized version where you can modify the UI, checkout https://github.com/AppLozic/Applozic-Web-Plugin/tree/master/message/advanced

Open message.html file and change the following parameters:


                
                var mckClientId = "customer"; //put user id here
                var mckClientAppId = "applozic-sample-app"; //application key generated in Step 1
 




  *Note-  Place Applozic plugin script after jquery script file at the bottom of body tag in your web page.

For sample, see [Web plugin](https://github.com/AppLozic/Applozic-Web-Plugin/tree/master/message/simple)

Step 5: To customize layout of plugin : 


    You can modify mck-sidebox-1.0.css class located at :
        
        https://github.com/AppLozic/Applozic-Web-Plugin/blob/master/message/advanced/css/app/mck-sidebox-1.0.css 


Step 6: To add auto suggest users list in to field (optional)
   
   You can bind auto suggest plugin on id
     
        mck-search
    
Step 7: Functions to load contacts and load tab (optional)
   
   You can call below functions to load contacts or load tab
     
        1.  $applozic.fn.applozic('loadContacts', contacts);     // contacts is the json of contacts as shown in message.html
        2.  $applozic.fn.applozic('loadTab', userId);            // userId of user whose tab to open for conversation 



For more customization -
    
   In order to get online status of users add parameter given below in script shown in step3 -
 
        olStatus: true        // optional

