# Specific Requirements

## 3.1 Functional Requirements

**FR00:** The system will allow creating an account as a buyer or seller (depending on the account type, different informational spaces will be available).  

**FR00.1:** The system will allow the seller to add a product with name, description, price, category, and photo.  

**FR00.2:** The system will generate rewards for customers who purchase from a seller (rewards provided by the seller, such as special discounts on their products or combo offers).  

**FR00.3:** Redeemable points system.  

**FR01:** The system will allow registering a user by entering a valid email and password.  
CA:  
- Validate correct email format.  
- Password must have at least 8 characters.  
- Registration is successful if the email is not already registered.  
- Upon registration, the user will be stored in the database.

**FR02:** The system will allow logging in and out securely using valid credentials.  
CA:  
- Login will be successful only if the email and password match a registered user.  
- The session remains active until the user logs out or closes the browser.  
- On logout, the session is removed from the system.

**FR03:** The system will send a password recovery link to the registered email when requested.  
CA:  
- The user must enter a registered email to receive the link.  
- The system sends a unique and temporary link to reset the password.  
- The link must expire after a set time (e.g., 24 hours).

**FR04:** The system will allow editing the basic profile, including name, photo, description, and location.  
CA:  
- The user may update any field independently.  
- Changes are saved immediately in the database.  
- If the photo is changed, it must be in a valid format (JPG, PNG).

**FR05:** The system will allow creating an entrepreneurship profile with name, business sector, and description.  
CA:  
- All required fields must be completed.  
- The profile will be stored in the database.  
- Duplicate names for the same user are not allowed.

**FR06:** The system will allow uploading a logo and images associated with the entrepreneurship.  
CA:  
- Valid image formats only (JPG, PNG).  
- Each file must not exceed the predefined size limit (e.g., 5MB).  
- Images are stored and linked to the corresponding entrepreneurship.

**FR07:** The system will allow editing or deleting an owned entrepreneurship profile.  
CA:  
- Only the owner can edit or delete.  
- Edits are saved correctly.  
- Deletion removes the entrepreneurship and its associated data from the system.

**FR08:** The system will display a list of entrepreneurship profiles and allow searching by name or category.  
CA:  
- The list loads with all registered profiles.  
- Search returns only matching results.  
- If none match, a message is shown.

**FR09:** The system will allow following an entrepreneurship profile to receive updates.  
CA:  
- The user can follow/unfollow.  
- The action is reflected immediately in the database.  
- Followed profiles appear in the user's connections list.

**FR10:** The system will allow private messaging between users (basic chat).  
CA:  
- Only registered users may send messages.  
- Messages are shown in chronological order.  
- The system stores the conversation history.

**FR11:** The system will allow leaving comments on product or entrepreneurship posts.  
CA:  
- Only registered users may comment.  
- Comments are stored with the corresponding post.  
- Comments are displayed in chronological order.

**FR12:** The system will allow creating posts with text and at least one image.  
CA:  
- Text is mandatory.  
- Image must be in a valid format (JPG, PNG).  
- Posts appear in the general and user feed.

**FR13:** The system will allow liking posts.  
CA:  
- Only registered users may like.  
- Users can like/unlike.  
- Like counters update in real-time or upon refresh.

**FR14:** The system will allow filtering posts by entrepreneurship or category.  
CA:  
- User can select a filter.  
- If no matches are found, a message is shown.

**FR15:** The system will allow searching for users by name or interests.  
CA:  
- Matches may be partial.  
- If no matches are found, a message is shown.

**FR16:** The system will recommend entrepreneurship profiles based on the categories followed by the user.  
CA:  
- Recommendations are based on category matches.  
- The list is shown in the user panel or feed.

**FR17:** The system will display a user panel with all posts and connections.  
CA:  
- Posts are shown by date.  
- Followed users and entrepreneurship profiles are displayed.

**FR18:** The system will include an FAQ section accessible from the main menu.  
CA:  
- Available to all users, even unregistered ones.  
- Content visible without external downloads.

**FR19:** The system will display a public profile page with a unique URL for each user or entrepreneurship profile.  
CA:  
- The URL is generated automatically.  
- The page shows only public information.

**FR20:** The system will allow switching between dark and light mode from settings.  
CA:  
- The change applies immediately.  
- The preference is saved for future sessions.

---

## 3.2 Usability Requirements
- **UR01:** Intuitive and responsive interface, adapting automatically to mobile, tablet, and desktop devices.  
- **UR02:** Image loading optimized to under 2 seconds per image on a 10 Mbps connection.  
- **UR03:** Any product findable within 3 clicks from the home page.  
- **UR04:** Search response time under 2 seconds.  
- **UR05:** Product registration completed in under 2 minutes.

---

## 3.3 Logical Database Requirements
- **LDR01:** Users table: id, name, email, type, points.  
- **LDR02:** Products table: id, seller_id, name, category, price, description, photo.  
- **LDR03:** Sales table: id, buyer_id, product_id, date, amount.  
- **LDR04:** Rewards table: user_id, accumulated_points, redeemed_points.  
- **LDR05:** The system will store a transaction history per user with a minimum retention of 12 months.

---

## 3.4 Constraints
- **CR01:** Must comply with Colombia’s Personal Data Protection Law (Law 1581 of 2012).  
- **CR02:** Hosting must have valid and active SSL support.  
- **CR03:** Initial version must support a maximum of 200 concurrent users.  
- **CR04:** The system must be developed using Django framework and SQLite database.
