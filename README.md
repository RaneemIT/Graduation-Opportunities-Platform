# Graduation-Opportunities-Platform
Developed a web-based platform that helps graduates discover training opportunities and filter them based on the skills they aim to acquire and develop.
# GradStart – Graduate Training Opportunities Platform

## 1. Project Overview

GradStart is a web-based platform designed to help fresh graduates find suitable training opportunities from different companies in one organized place.

The platform aims to simplify the search process by allowing graduates to browse, search, and filter training opportunities based on the skills they want to gain or develop.

Unlike general job platforms, GradStart focuses specifically on training opportunities for fresh graduates.

## 2. Problem Statement

Fresh graduates often face difficulties finding suitable training opportunities because information is scattered across different websites, social media platforms, and company pages.

This makes the search process time-consuming and may cause graduates to miss relevant opportunities or application deadlines.

GradStart addresses this problem by collecting training opportunities in one organized platform.

## 3. Project Objectives

- Provide one organized platform for training opportunities.
- Help graduates find opportunities that match their interests and skills.
- Reduce the time and effort spent searching across multiple platforms.
- Provide clear and complete information about each opportunity.
- Allow graduates to save opportunities for later.
- Help administrators manage and update training opportunities.

## 4. Target Users

### Graduates
Fresh university graduates looking for training opportunities to gain practical experience and develop their professional skills.

### Administrators
The GradStart administration team responsible for managing training opportunities, including adding, editing, and deleting listings.

*Training companies do not have accounts on the platform.*

## 5. Main Features

### Graduate Features
- User Registration and Login.
- Logout.
- Password Reset.
- Browse Available Training Opportunities.
- Search Opportunities by Keywords.
- Filter Opportunities Based on Skills to Be Acquired or Developed.
- View Complete Opportunity Details.
- Bookmark Training Opportunities.
- View Saved Opportunities.
- View Profile Information.

### Administrator Features
- Secure Administrator Login.
- Admin Dashboard.
- Add New Training Opportunities.
- View Existing Opportunities.
- Edit Opportunity Information.
- Delete Outdated or Closed Opportunities.

### Application Process
The Apply Now button redirects graduates to the company's official application link or email.

Applications are completed outside GradStart.

## 6. Technologies Used

### Frontend
- HTML
- CSS
- JavaScript

### Backend
- PHP

### Database
- MySQL

### Development Methodology
- Scrum / Agile
- Two Development Sprints

## 7. System Architecture

GradStart follows a Client-Server Architecture.

**Client Side:**
Provides the user interfaces for graduates and administrators, allowing them to interact with the platform.

**Server Side:**
Uses PHP to process requests, handle authentication, manage training opportunities, perform searches and filtering, and manage bookmarks.

**Database:**
MySQL stores user accounts, training opportunities, and bookmarked opportunities.

## 8. Database Design

The database consists of the following main entities:

### User
Stores shared information for system users.

### Graduate
Stores graduate account information:
- user_id
- name
- email
- password_hash

### Admin
Stores administrator account information:
- user_id
- name
- email
- password_hash

### Opportunity
Stores training opportunity information:
- opportunity_id
- title
- company
- description
- location
- duration
- skills_to_be_acquired
- deadline
- application_link
- admin_id

### Bookmark
Stores saved opportunities:
- bookmark_id
- graduate_id
- opportunity_id

The database uses primary keys and foreign keys to maintain relationships between entities. A unique constraint prevents graduates from bookmarking the same opportunity more than once.

## 9. Testing

The system was evaluated through three testing approaches:

- User Story Acceptance Testing.
- Integration Testing.
- User Acceptance Testing.

Testing results:
- 36 user story test cases passed.
- Both documented integration testing scenarios passed.
- Five participants completed all assigned tasks.
- User Acceptance Testing achieved a 100% task completion rate.

## 10. Project Limitations

- The platform is initially available in English only.
- Applications are completed through external company links or email.
- CV uploads are not supported.
- Application status tracking is not included.
- Acceptance and rejection decisions are not managed through the platform.
- The system was tested on a local server and was not deployed online.

## 11. Future Improvements

- Deploy the platform online.
- Improve the filtering experience.
- Enhance website navigation and interface design.
- Conduct further testing with more participants.
- Introduce additional improvements based on user feedback.

## 12. Installation and Setup

To run GradStart locally:

1. Install MAMP.
2. Start Apache and MySQL.
3. Place the project folder inside the `htdocs` directory.
4. Open phpMyAdmin.
5. Create the GradStart database.
6. Import the provided SQL database file.
7. Configure the database connection in the PHP configuration file.
8. Open the project through your browser using localhost.

## 13. Project Status

Academic project developed as part of the IT 320 Software Product Release course at King Saud University.

The system was developed and tested locally and has not been deployed online.
