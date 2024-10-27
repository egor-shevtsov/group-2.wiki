User Use Cases

UC1: Create Account (Local or OAuth)
Main Actors: User
Precondition: User is not logged in.
Description: Enables the user to create an account using either local credentials or Google OAuth. The account is identified by a unique username, and the user can choose a preferred method of login.
Postcondition: A new user account is created, and the user is either directed to log in or automatically logged in based on the account creation method.

UC2: Login
Main Actors: User
Precondition: User has an existing account.
Description: Allows the user to log into their account using local credentials or Google OAuth. Re-authentication is required after 30 minutes of inactivity.
Postcondition: User is logged in and has access to personalized features like history, bookmarks, and notifications.

UC3:Set Location (Manual or Automatic)
Main Actors: User
Precondition: User is logged in or using the app as a guest.
Description: User selects a location either by automatic geolocation, placing a marker on the map, or entering an address in a search bar. This location will serve as the starting point for gym recommendations.
Postcondition: The user’s location is set and saved for the current session and for future searches.

UC4: Set Search Criteria
Main Actors: User
Precondition: User has set a location.
Description: User customizes their search by setting travel time, travel cost, gym ratings, congestion levels, and membership prices, prioritizing each with adjustable sliders.
Postcondition: User’s search criteria are saved, forming the basis for future gym recommendations.

UC5: Request Gym Recommendations
Main Actors: User
Precondition: User has set a location and search criteria.
Description: User submits a request for gym recommendations based on selected criteria. The system analyzes available gyms and ranks the top 5 based on the user’s priorities.
Postcondition: A list of the top 5 recommended gyms, with details, is displayed on the map.

UC6: View Gym Recommendation Results
Main Actors: User
Precondition: User has submitted a recommendation request.
Description: Displays the list of recommended gyms on a map with ratings and details for each. Alternate gyms (if any) are marked differently to indicate missing data.
Postcondition: User can view gym recommendations on a map, alongside all relevant information for each gym.

UC7: Bookmark Gym 
Main Actors: Authenticated User
Precondition: User is logged in and has selected a gym to bookmark.
Description: User bookmarks a gym to receive future notifications if the gym’s data changes, such as membership price or congestion rating.
Postcondition: Gym is added to the user’s list of bookmarks, and the user will be notified of any updates.

UC8:Rate Gym (Overall and Congestion)
Main Actors: Authenticated User
Precondition: User is logged in and viewing a gym’s profile.
Description: User rates the gym’s overall quality and congestion level, specifying factors like average waiting time and perceived crowding.
Postcondition: Rating is submitted and averaged with other user and Google ratings, updating the gym’s profile.

UC9: View Request History
Main Actors: Authenticated User
Precondition: User is logged in and has submitted at least one recommendation request.
Description: User can access a list of past recommendation requests, viewing criteria and gym data as of the original request date.
Postcondition: User can browse previous results, and if any information has changed since the request, a note indicates the update.

UC10: Browse Request History
Main Actors: Authenticated User
Precondition: User is logged in and has at least one past request.
Description: User can rename and navigate past requests, reviewing specific details and ratings of previously recommended gyms.
Postcondition: User can view, rename, and manage past request entries.

UC11: Receive Notifications
Main Actors: Authenticated User
Precondition: User is logged in with one or more bookmarked gyms.
Description: User receives notifications for any updates related to bookmarked gyms, such as changes in membership price or congestion rating.
Postcondition: Notifications appear in the user’s dashboard, with a log of all relevant gym updates.

Gym Owner Use Cases

UC12: Request Ownership of Gym
Main Actors: Gym Owner
Precondition: Gym Owner has a registered account.
Description: Gym Owner requests ownership of a gym’s profile to manage its data. An administrator must approve the request.
Postcondition: Ownership request is submitted and awaits administrator approval.

UC13: Manage Gym Information
Main Actors: Gym Owner (Post-Approval)
Precondition: Ownership request is approved by an administrator.
Description: Gym Owner can update gym details, such as membership price and working hours. This overrides existing Google data except for user ratings.
Postcondition: Updated gym data is saved and available to users.

UC14: Mark Gym Availability
Main Actors: Gym Owner
Precondition: Gym Owner has editing privileges for a gym.
Description: Gym Owner sets the gym status as temporarily or permanently unavailable to prevent it from appearing in new recommendations.
Postcondition: Gym status is updated, and unavailable gyms are excluded from recommendations.

UC15: View Ratings
Main Actors: Gym Owner
Precondition: Gym has received ratings.
Description: Gym Owner views overall and congestion ratings to assess gym performance and customer experience.
Postcondition: Gym Owner sees combined local and Google ratings for overall insight into gym performance.

Administrator Use Cases

UC16: Approve Gym Ownership Request
Main Actors: Administrator
Precondition: Gym Owner has submitted an ownership request.
Description: Administrator reviews and either approves or declines gym ownership requests on a per-gym basis.
Postcondition: Gym ownership is granted or denied, allowing or restricting Gym Owner access to management features.

UC17: Manage Administrator Accounts
Main Actors: Administrator
Precondition: User is logged in as an administrator.
Description: Allows an administrator to create or delete other administrator accounts.
Postcondition: Administrator account is successfully created or deleted.

System Use Cases

UC18: Update Gym Information
Main Actors: System
Precondition: Gym information changes on Google or by Gym Owner.
Description: System synchronizes Google-provided data with local information, prioritizing Gym Owner data except for ratings.
Postcondition: Updated gym information is available to users in real-time or near-real-time.

UC19: Send Notifications to Users
Main Actors: System
Precondition: A bookmarked gym’s information changes.
Description: System sends notifications to users who have bookmarked a gym if any key data is updated.
Postcondition: Users receive notifications in their accounts about gym updates.

UC20: Encrypt Data
Main Actors: System
Precondition: User data is in transit or at rest in the database.
Description: System encrypts sensitive data during transmission and stores passwords securely.
Postcondition: User data remains secure, compliant with security standards.

UC21: Re-authenticate Session
Main Actors: System, User
Precondition: User has been inactive for 30 minutes.
Description: User is prompted to re-authenticate to continue using the app after a session timeout.
Postcondition: Session is either renewed or ended based on the user’s action.


![GymRecommender](https://github.com/user-attachments/assets/10427b51-39c6-4880-a67e-030f5be98db3)
