# User Manual

# Installation
* To use the application, head over to http://www.easy-meet-w21project.com/ (it may take a bit to start if it hasn’t been accessed in a while).
* Have a good network
# Use Instructions

* ## Primary User: Sending Invitations & sharing schedules
     Log in with your Google account to sync your calendar with the application. 
     Once you’ve done that, you can send an invitation to someone.
     ## 1. Login

     * Click on the Login button on the left top corner of the page to log in with your Google account.

     ![login](https://i.imgur.com/hdtZZXF.png)

     * The Google login page will pop up and ask for your google email and password to log in.
    

     ![Signin with google](https://i.imgur.com/cRe4G1t.png)

     * If this is your first-time login, the following step for syncing your calendar is required.

     ## 2. Sync Calander

     * If this is your first-time login, it will first verify if you want to give the website permission to access your account for safety.
     * Since our application has not been verified by Google, we need to whitelist our users' emails on our google developer console before they can actually run the app properly.
     * Keerti and Doruk's emails are whitelisted already so they are free to test our project.
     ![test users](https://i.imgur.com/4Kpcb0Q.png)
     
     * Click "Continue" 

     ![Verify App](https://i.imgur.com/lcrrKy7.png)
     

     * Then it will ask you for permission to access your Google calendar. 
     * Click "Allow'

     ![agree on access Google Calendar](https://i.imgur.com/g83f9AD.png)

     * Since we just need permission to access the calendar, so just mark on the last entry. (It should be automatically marked by default). 
     * click "Allow" 

     ![agree permission](https://i.imgur.com/cvo9MrJ.png)

     * After logging in, the following home page should show up.
     * Now the login becomes logout, you will be logged out if you click on it.
     * "Home" will direct you to the home page, which is the current page.
     * "My Calendar" will display the synced google calendar.

     ![Home page](https://i.imgur.com/sfDKHL9.png)

     ## 3. Modify your Calendar 

     * Click on "My Calendar" to view your calendar

     ![Generate the link](https://i.imgur.com/SukgPBA.png)

     * The Calendar will show this week's schedule by default, you can toggle between different days/weeks/months (depends on the display form) by clicking the left/right arrow.
     * the calendar will display the schedule in weeks by default, but you can switch the display form to day/month by clicking the "week" on the right top corner.
     * "Today" will direct you to the current day/week/month (also depends on the display form). 
   
     ![today button](https://i.imgur.com/LqpNwRx.png)
  
     * Double click on the time slot you want to add an event in.

     ![calendar](https://i.imgur.com/4A2uBPE.png)

     * Put down your event information and save.
     * You can also click on the "X" to discard the change.

     ![mmodify events](https://i.imgur.com/Ax6AzPC.png)

    * Add the event successfully 
    * The invitee then would see this time slot as "not available."

    ![add event](https://i.imgur.com/m7jWdQL.png)

     ## 4. Generate the Link

     * Click the "Generate Invitation"
      
     ![generate link](https://i.imgur.com/j7esAq4.png)

     ## 5. Put Information
 
     * input invitee's name and email

     ![invite info](https://i.imgur.com/RDqtv2Q.png)

     * If either the name or email is invalid, the following error message will pop up after sending it.

     ![Imgur](https://i.imgur.com/XMgJbsq.png)

     ## 6. Send Invitation

     * if the name and email are valid, it will display the message that the invitation has been successfully sent. 

     ![attempting inv](https://i.imgur.com/kZ7WwXg.png)
     ![succ inv](https://i.imgur.com/a9UWeqH.png)
    

* ## Secondary User: Receiving Invitations & making an appointment 
* Secondary users can click the link in their email, and they’ll be directed to a page where they can see the inviter's available times without the requirement of logging in. Once they choose one, the inviter's calendar will be updated and the meeting will be scheduled.
     ## 1. Receive Invitation
    
     * The invitee who gets invited should have the following email with the link.

     ![inv email](https://i.imgur.com/EqTSkTW.png)

     ## 2. Open the Invitation Link

     * click on the "Eazy Meet" link, and it will direct you to the invitation page.
     * *It might take a few seconds to load your calendar.

     ![loading page](https://i.imgur.com/Itx3h1C.png)

     * If something went wrong, ie, the invitation is expired or the id is invalid, the error page will show up.
    
     ![error page](https://i.imgur.com/vDwuFGG.png)
 
     ## 3. Pick your timeslot 

     * After loading is finished, the inviter's calendar will be displayed, which all the events added by the inviter or other invitees are marked as "unavailable."

     ![inviteecalendar](https://i.imgur.com/TjlReKy.png)
     ## 4. Edit your appointment

     * double click on the free time slots to add an appointment in, and input the appointment information. 

     ![appointment](https://i.imgur.com/ps8dtYP.png)

     ## 5. Save

    * After saving it, it will display the success page.
    * If you refresh/reenter this page, this page will show the expiration page since the appointment with this invitation was already made.
    * If you want to make another appointment, another invitation is required.

    ![success](https://i.imgur.com/T6C7cMg.png) 

    * the appointment will be added to the inviter's calendar, and the inviter could see it from his calendar's page.

    ![added](https://i.imgur.com/yZPNyiD.png)

    * if the user plans to make another appointment, he is able to see his previous appointment but not able to edit it.    

    ![another appointment](https://i.imgur.com/OhTwVw4.png)
