# Testing Party Instructions

Welcome to the testing party! Please follow the instructions below to help us test various features of the application.

---

Link: http://fiton-dev-without-template.us-west-2.elasticbeanstalk.com/

## Admin Accounts:


    ------------------------------------------------------------------------------------------------------------------------------------
    |     User:     |     Professor      |      TA        |     Team 1       |       Team 3      |       Team 4      |      Team 5     | 
    ------------------------------------------------------------------------------------------------------------------------------------
    |   Username:   |     prof_admin     |    ta_admin    |   team1_admin    |     team3_admin   |     team4_admin   |    team5_admin  |
    ------------------------------------------------------------------------------------------------------------------------------------
    |   Password:   |     prof_admin     |    ta_admin    |   team1_admin    |     team3_admin   |     team4_admin   |    team5_admin  | 
    ------------------------------------------------------------------------------------------------------------------------------------


## Steps to Follow:

1. **Create a New Account**
   - Complete the registration form and set a password 
   - Use a real email address to test the reset password functionality 

2. **Login**
   - Use the credentials you just created to log in.

3. **Edit Your Profile**
   - You can add a profile picture, phone number, address, bio, or even update your name, gender, date of birth

4. **Apply to Become a Fitness Trainer** (Only available for regular User Persona)
   - Complete the application form
   - Only PDFs are accepted for the file attachment

5. **Navigate to the Forums**
   - Try using the filters to search and filter through threads  

6. **Create a Thread, Post, or a Reply**
   - You can either create your own Thread, or Post to an existing one, and Reply to others' existing Posts in the Thread
   - You can delete your own Posts and Replies in any Thread, but not the Thread itself
   - You can Like or Report any Thread or Post

7. **Download Google Fit and Link Your Google Account (If gmail was provided for testing)**
   - Download Google Fit app on your phone
   - Link your Google account to sync fitness data with your Apple Watch or other smartwatch
   - If you do not have smartwatch, you can link it with the "Health App" on any iPhone
   
8. **Sign In with Google (If gmail was provided for testing)**
   - Navigate to the Metrics (redirected to Profile) section and click "Sign in with Google"
   - Navigate back to the Metrics Page for viewing the realtime Health data

9. **Add Manual Data**
   - Feel free to add any 'allowed' manual data to your Metrics (Please make note of the what Metrics not to test in this feature below) 

   ***  
   *****Note:***** The regular user authentication on our app 'FitOn', with a real or a fake email ID, is different from the Google Authentication of only a valid email account
   ***  

10. **Admin Account Login**
    - Log in with the `team<your number>_admin` account (e.g., `team1_admin`, ta_admin, prof_admin)
    - The password is the same as the username
    - This account has regular user permissions plus administrative features

11. **Ban or Mute Your Created Account**
    - Ensure the account you created has posted a thread or reply before banning or muting it.

12. **Review Fitness Trainer Applications**
    - As an admin, you can view and either accept or deny applications.

13. **Test Forum Access as Banned/Muted Account**
    - Log out and then log in as the account you banned/muted.
    - Check the forum access restrictions.

14. **Unban/Unmute Account**
    - Log back into the admin account.
    - Unban or unmute the account and verify the restored forum access.

15. **Fitness Trainers Request User Data**
    - If logged in as a Fitness Trainer, Fitness Trainer will be able to request user data from the Users tab. 

---

## What Not to Test:
1. Multiple Reset Password Requests
   - After submitting your email and seeing "Password Reset Email Sent: Please check your email for a link to reset your password," do not go back to the previous page (inputting email) and make another password request
   - Please only make one password request

2. Forum Filter By Type:
   - Do not filter the threads by Thread or Reply
   - Do not expect any of the filters to retain the "state" after clicking on the "Apply Filter" button, it will be reset instantaneously

3. Manual Entry of Certain Health Metrics: 
   - In the Metrics page, (after authenticating with Google), do not manually add values for the following data types: Sleep Data, Exercises, Blood Pressure & Glucose

4. A regular user Accepting or Denying or Providing Access to Fitness Trainers  
   - In the "Fitness Trainers" page for a regular user, the buttons to "Accept", "Deny", and "Provide Access" buttons are not to be tested



Enjoy testing and have fun!
