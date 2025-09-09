This section provides a comprehensive overview of the second project delivery, which focuses on the design, development, and management aspects of the system. Each subsection corresponds to a critical component of the project, contributing to a deeper understanding of both its structure and progress. The breakdown is as follows:

## Deployment Diagram
A visual representation of how the system is deployed across hardware and network infrastructures.
<img width="1856" height="644" alt="image" src="https://github.com/user-attachments/assets/d7a0aa97-9dad-4833-ab41-2805b0ccaa69" />

The diagram represents the distributed architecture of the application:

- Users access the system through the web/mobile client, which communicates with the application server.
- The application server handles the business logic and connects to:
- The database for structured information.
- The file server/CDN for images.
- The messaging service for real-time chat.


## Component Diagram
Details the software architecture by showing how components are organized and interact within the system.
<img width="1134" height="670" alt="image" src="https://github.com/user-attachments/assets/30f6676b-528c-4f02-951d-27429694e2d9" />
The diagram reflects a modular architecture, where the mobile app acts as the main client, the Django backend organizes the logic into specialized components, the PostgreSQL database supports persistence, and external services extend functionality with payments and email.

## Data Model
Illustrates the database schema, including entities, relationships, and key attributes critical to data storage and integrity.
<img width="1183" height="495" alt="image" src="https://github.com/user-attachments/assets/8f6fdc97-0a18-4422-8fb3-6e0dd5d9e2fd" />
The database model clearly organizes the system's key entities and relationships, ensuring integrity, scalability, and efficient information management to support the platform's core functions.

## Mockups
UI/UX mockups that reflect the system's design and user interaction flow.

---

## 1. Login

<img width="899" height="915" alt="Screenshot 2025-09-08 152330" src="https://github.com/user-attachments/assets/de6977c9-308c-474d-86d4-25ea953ede73" />

**Description:**  
Login screen with username and password fields.  
Includes buttons to log in, register, and recover password.

---

## 2. Main Page

<img width="895" height="928" alt="Screenshot 2025-09-08 151753" src="https://github.com/user-attachments/assets/66e25122-8b89-4cbe-91ca-8b711e85716d" />

**Description:**  
Main dashboard displaying an overview of the system and quick access to the main functionalities.

---

## 3. Publish Offer

<img width="893" height="926" alt="Screenshot 2025-09-08 152033" src="https://github.com/user-attachments/assets/6bf929ed-319f-4792-a140-0eef5db26867" />

**Description:**  
Form for creating new internal offers.  
Includes fields such as title, description, date, and responsible person.

---

## 4. Search Bar

<img width="903" height="924" alt="Screenshot 2025-09-08 152223" src="https://github.com/user-attachments/assets/50a735a9-f1c3-4ca0-b342-b1e2392c118e" />

**Description:**  
View displaying all offers created in the system.  
Allows users to see basic information and access edit or delete options.

---

## 5. Product Details

<img width="880" height="876" alt="Screenshot 2025-09-08 152521" src="https://github.com/user-attachments/assets/379a3ff2-4f8d-43e5-84d2-352760e5cd5b" />

**Description:**  
Screen showing the full details of a selected offer.  
Includes buttons to edit, delete, and return to the list.

---

## 6. Create Account

<img width="902" height="920" alt="Screenshot 2025-09-08 152353" src="https://github.com/user-attachments/assets/1b6faefa-c776-43eb-91b3-a608467e854b" />

**Description:**  
Form to create a new account in the system.  
Allows entering user details such as name, email, and password.

---

## 7. Menu

<img width="900" height="925" alt="Screenshot 2025-09-08 152247" src="https://github.com/user-attachments/assets/f0808f98-c1f7-43f0-9f88-f68c03f307cc" />

**Description:**  
Section that provides navigation options for the system.  
Includes access to main modules and settings.

---

## 8. User Profile

<img width="899" height="931" alt="Screenshot 2025-09-08 151922" src="https://github.com/user-attachments/assets/96a0464d-37fe-406c-8093-e16799d7547c" />

**Description:**  
Screen showing the logged-in user's information.  
Allows users to view personal details and make basic profile updates.

---

## 9. Message Bar

<img width="893" height="893" alt="Screenshot 2025-09-08 152133" src="https://github.com/user-attachments/assets/ece13225-13cc-4340-9242-4f5cd9339643" />

**Description:**  
Section for sending and receiving messages inside the platform.  
Enables communication between users with quick access to notifications.


## Repository
The GitHub repository contains the project's source code, version history, and collaboration details.
<img width="1648" height="913" alt="image" src="https://github.com/user-attachments/assets/9b1845b3-5319-4766-8e34-de7d2a5f4fcc" />
<img width="1665" height="875" alt="image" src="https://github.com/user-attachments/assets/7911db0f-8010-4c69-a019-f4b8b9fb07d1" />
The information of how you can execute the program, can be found in the Readme of the branch "PageDev"

## Video
A video demonstration explaining the functionality, features, and overall scope of the current project state.

Link: https://youtu.be/TJXj-fSu4Lo

## Project Management
An overview of the tools, methodologies, and planning used to manage the project's development process.

## First Sprint

For this Sprint, we split up the work by following these tasks, that were assigned for each team member, and for more organization, we included Milestones

### Design and possible features
![Milestone 1](https://github.com/user-attachments/assets/ffa0903e-f0eb-48b7-b9d2-1345c3d795a9)

### Development Stage #1
![Milestone 2](https://github.com/user-attachments/assets/34f2aae7-2f08-4558-9882-57713cda4e5e)

## Weekly meetings
Also, the team did weekly meetings every friday, to see how the project was being developed, although there´is no images showing this meetings, we got a little list to do for every meeting and it´s respective summary.

## Meeting #1 (August 29/2025)
### To do list
- Assign tasks for each team member (Alexander)
- Do a little activity for beggin (Alexander)
- Make the first prototype designs (Erick and Juan David)
- Work in the landing page (Cristian and Mateo)
- Keep track on the work (Alexander)
- Make the workflow and architecture diagrams (Cristian and Mateo)
- Prepare the documentation in the Wiki (Alexander)
- Make a summary of the meeting (Alexander)

### Summary
In this meeting, for the first sprint of the project, we begin assigning tasks for each team member, and putting these tasks on a milestone, with the aim of achieve a specific progress in a deadline. After assigning task, we did a little activity, asking everyone what did they do last week, what difficulties did faced during the week, related to the project, and what you can do to keep the same work speed rate. 

In the next instance, every team member started to do their tasks, obviously asking certain question to the Scrum Master, of how they can make some stuff for the project, or showing ideas of how things could be implemented in the project, and discarding others. Finally, the meeting was closed, leaving everything ready for each member, over the course of 5 days until Wednesday, September 3/2025, to complete their tasks, and then show them to the Scrum Master.

Besides, the Scrum Master was tasked with documenting this meeting and uploading evidence to the project wiki.

## Meeting #2 (September 3/2025)
### To do list
- Check out the work made (All the team)
- Approval (Alexander)
- Record a video (All the team)

### Summary #2
For this meeting, the work done by each team member was reviewed. This was done thoroughly to ensure everything met the requirements. Afterwards, the work was approved, considering that everything was in order.

Finally, a video was recorded explaining what had been done for this first sprint. The video included a brief reminder of the problem being worked on, flowcharts and architecture diagrams of the project, a preview of the first prototype, and finally, comments on the expected progress for the next sprint.

The meeting was closed with the video being sent, and once again, the task of documenting the meeting in the project wiki was assigned to the Scrum Master.

---

Each of these elements plays a vital role in demonstrating the current state and maturity of the project.