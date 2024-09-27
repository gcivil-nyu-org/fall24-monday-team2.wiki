# High-Level Analysis

## 1. Diagram
- Add your diagram here, possibly by embedding an image or linking to an external diagram

## 2. User Personas

### 2.1 User
Description of the User persona, including key characteristics, goals, and challenges
*  Users can measure their workouts and see detailed graphs about their fitness
* Set goals for their workouts
* Direct message other users
* Can react / comment on other people’s milestones and forum posts

### 2.2 Fitness Trainer
Description of the Fitness Trainer persona, outlining their role, responsibilities, and goals within the system
* Special type of users which are approved by admins
* Can post general workout plans or dietary programs both for the general public and tailored to a specific user
* Everything a regular user can do

### 2.3 Admin
Overview of the Admin persona, including their control over user data and system configurations
* Administrative actions against other users such as deleting a post, banning a user
* Verify users to become personal trainers
* Everything a fitness trainer can do

## 3. Epics

### 3.1 Epic 1: User Registration - User,
- As a user, I want to be able to create an account by signing up with Google Authentication.
- As a user, I want to be able to choose my username.

### 3.2 Epic 2: Login - User, Fitness Trainer, Admin
- As a user / FT / Admin, I want to be able to reset my password via email (Tentative).
- As a user / FT / Admin, I want to be able to login with my Google Account.
- As a user / FT / Admin, I want to be able to get a login error if I am trying to login with an incorrect password.

### 3.3 Epic 3: View Metrics & Workouts - User, Fitness Trainer, Admin
- As a user / FT / Admin, I want to be able to view my BMI, Heart rate, and daily steps so I can track my progress.
- As a user / FT / Admin, I want to be able to view my sleep score (calculated from my sleep patterns) so I can improve my sleep.
- As a user / FT / Admin, I want to be able to generate and view personalized workout plans (based on my health data) so I can improve my fitness.
- As a user / FT / Admin, I want to be able to delete old, and/or regenerate new, workout plans so I can keep the exercise plans updated.

### 3.4 Epic 4: Edit Profile & Set Goals - User, Fitness Trainer, Admin
- As a user / FT / Admin, I want to be able to view/edit my account profile so I can see my personal details at one place and keep it up to date.
- As a user / FT, I want to be able to deactivate my account so I can choose to stop sending my health data to the application.
- As a user / FT / Admin, I want to be able to set, view and track personal fitness goals (based on my metrics and workout recommendations), so I can be motivated to workout.
- As a user / FT / Admin, I want to be able to edit or delete, my personal fitness goals, so I can adapt to new workout plans.

### 3.5 Epic 5: Enter Data Manually - User, Fitness Trainer, Admin
- As a user / FT / Admin, I want to be able to manually enter my health metrics (such as weight, calories, burned, steps, and heart rate).
- As a user / FT / Admin, I want to be able to select the date for which the data applies so that I can accurately log past data.
- As a user / FT / Admin, I want to be able to edit or delete manually entered data in case I make a mistake.
- As a fitness trainer, I want to be able to enter workout results for my clients so that I can keep track of their progress (Tentative).
- As an admin, I want to ensure that manual data entries follow reasonable validation rules to maintain data integrity. 

### 3.6 Epic 6: Forum Interaction & Direct Messaging - User, Fitness Trainer, Admin
- As a user / FT / Admin, I want to be able to post questions or share my experiences in a fitness forum so that I can connect with others and get advice.
- As a user / FT / Admin, I want to be able to interact with other forum users by liking, commenting on, and sharing posts to engage with the community
- As a user / FT / Admin, I want to be able to send and receive direct messages with other users and fitness trainers so that I can privately discuss my fitness journey or get personalized advice.
- As an Admin, I want to be able to moderate forum discussions and review direct messages for any inappropriate content to maintain a safe and respectful environment. (Reviewing DM might be a breach in privacy.)

### 3.7 Epic 7: Apply to be a Fitness Trainer - User
- As a user, I want to be able to apply to be a fitness trainer on the application.
- As an Admin, I want to be able to view the list of Fitness Trainer Applications.

### 3.8 Epic 8: View User Info [After Request] - Fitness Trainer
- As a fitness trainer, I want to be able to request to view a specific user's information.
- As a fitness trainer, I want to be able to view a specific user's health metrics, information, and workout goals.

### 3.9 Epic 9: Create Workout Plans - Fitness Trainer
- As a fitness trainer, I want to be able to access user health data (heart rate, steps, BMI) to create personalized workout plans when they request one.
- As a fitness trainer, I want to be able to design and share general workout plans for all users.
- As a fitness trainer, I want to be able to create dietary programs alongside workout regimens.

### 3.10 Epic 10: Forum Moderation - Admin
- As an Admin, I want to be able to review and remove inappropriate or harmful forum posts.
- As an Admin, I want to be able to issue warnings, mute, or ban users for violating community guidelines.
- As an Admin, I want to be able to oversee all forum content to ensure compliance with rules.

### 3.11 Epic 11: Accept / Reject Fitness Trainer Applications - Admin
- As an Admin, I want to be able to accept or deny Fitness Trainer Applications.
- As an Admin, I want to provide a reason for rejection (Tentative).
- As a User, I want to be able to see a rejection reason for the application (Tentative).

### 3.12 Epic 12: Manage Users [Ban, Mute, Warn] - Admin
- As an Admin, I want to be able to ban a user from the forums.
- As an Admin, I want to be able to mute a user from the forums.
- As an Admin, I want to be able to warn a user from the forums.
- As a User, I want to be able to see why action was taken against me.



