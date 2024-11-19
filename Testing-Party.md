# Testing Party Instructions

Welcome to the testing party! Please follow the instructions below to help us test various features of the application.

---

Link: http://fiton-dev-without-template.us-west-2.elasticbeanstalk.com/

## Steps to Follow:

1. **Create a New Account**
   - Complete the registration form and set a password.
   - Use a real email address to test the reset password functionality.

2. **Login**
   - Use the credentials you just created to log in.

3. **Edit Your Profile**
   - You can add a phone number, address, or even apply to be a fitness trainer.

4. **Apply to Be a Fitness Trainer**
   - Complete the application form.
   - Only PDFs are accepted for the file attachment.

5. **Navigate to the Forums**
   - Try using the filters to sort through threads.

6. **Create or Reply to a Post**
   - You can either create your own thread or reply to an existing one.
   - Feel free to comment on a thread or reply to a specific post.

7. **Download Google Fit and Link Your Google Account (If gmail was provided for testing)**
   - Download Google Fit on your phone.
   - Link your Google account to sync fitness data with your Apple Watch or other smartwatch.
8. **Sign In with Google (If gmail was provided for testing)**
   - Navigate to the metrics section and click "Sign in with Google."

9. **Add Manual Data**
   - Feel free to add any manual data to your metrics.

10. **Admin Account Login**
    - Log in with the `team<your number>_admin` account (e.g., `team1_admin`, ta_admin, prof_admin).
    - The password is the same as the username.
    - This account has regular user permissions plus administrative features.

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
