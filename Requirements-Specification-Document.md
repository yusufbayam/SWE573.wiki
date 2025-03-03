## Purpose

The purpose of this document is to present a detailed description of the “Connect The Dots” project. This document will explain the purpose, scope, boundaries, and features of the system. It contains the answers to questions such as what the system will do, how the system should react to external stimuli, and under which constraints the system should operate. This document is intended for both the stakeholders and developers of the system.

## Scope of The Project

The aim of this project is to provide an environment for users to study, research, gain, and share knowledge in a collaborative manner. Users will be able to create, contribute, and have discussions on any topic they are interested in. This project will provide data visualization of related discussion items in a connected manner.

## <a name="1-Functional-Requirements"></a> 1. Functional Requirements

### <a name="1-1-Registration And Login"></a> 1.1. Registration And Login
* **1.1.1.** Users shall be able to register to the system with an unique e-mail, unique username, password, age and profession data.
* **1.1.2.** Users shall be over 18 years old.
* **1.1.3.** Users shall be able to login using their e-mail and password.

### <a name="1-2-User Roles"></a> 1.2. User Roles
* **1.2.1.** There shall be two types of users in the system; admins and regular users.
* **1.2.2.** A regular user shall be able to create spaces.
* **1.2.3.** A regular user shall be able to join spaces as collaborator.
* **1.2.4.** A regular user shall be able to participate in discussion in a joined space.
* **1.2.5.** A regular user shall be able to reply and vote on discussions in a joined space.
* **1.2.6.** A regular user shall be able to add, delete or modify nodes in a joined space.
* **1.2.7.** A regular user shall be able to add or remove connection between nodes in a joined space.
* **1.2.8.** An admin shall be able to do everything a regular user can.
* **1.2.9.** An admin shall be able to remove any space.
* **1.2.10.** An admin shall be able to remove any discussion in a space.
* **1.2.11.** An admin shall be able to delete any irrelevant, inappropriate or incorrect nodes in a space.

### <a name="1-3-Collaboration Spaces"></a> 1.3. Collaboration Spaces
* **1.3.1.** A space shall have a title, graphical visualization and discussion.
* **1.3.2.** A space should have tags to make it easier for users to categorize, search and find spaces in an easier manner.
* **1.3.3.** Users shall be able to add new nodes by connecting them to existing nodes in a space.
* **1.3.4.** The graphical visualization of a space shall show relation between contents of the space by nodes and edges.
* **1.3.5.** Discussions shall be stored with version history.
* **1.3.6.** Users shall view the recent activity in a space. This activity shall list recently added content, recent discussions, recently joined collaborators by chronological order.

### <a name="1-4-Search"></a> 1.4. Search
* **1.4.1.** A user shall be able to search for spaces by title and tags.
* **1.4.2.** A user shall be able to search for other users by username.

### <a name="1-5-Browsing"></a> 1.5. Browsing
* **1.5.1.** A user shall be able to browse new and trending spaces.

### <a name="1-6-User Profile"></a> 1.6. User Profile
* **1.6.1.** User profile page shall not expose users’ real name or any sensitive information.
* **1.6.2.** User profile page shall show users’ information related to the application such as username, age and profession.
* **1.6.3.** User profile page shall list users’ spaces, collaborations.

## <a name="2-Non-functional Requirements"></a> 2. Non-functional Requirements

### <a name="2-1-Performance"></a> 2.1. Performance
* **2.1.1.** The system should have a responsive UI to support using the project on mobile devices.
* **2.1.2.** The system shall have smooth and accessible UI/UX.

### <a name="2-2-Reliability"></a> 2.2. Reliability
* **2.2.1.** The system shall ensure 99.9% uptime.

### <a name="2-3-Security"></a> 2.3. Security
* **2.3.1.** The collected sensitive data shall be encrypted and then saved in database.
* **2.3.2.** The system shall use HTTPS as communication protocol.

### <a name="2-4-Accessibility"></a> 2.4. Accessibility
* **2.4.1.** The system shall have English as main language.
* **2.4.2.** The system should have localization for different languages.

## <a name="3-System Architecture"></a> 3. System Architecture

### <a name="3-1-Architecture"></a> 3.1. Architecture
* **3.1.1.** The system shall be a available as a web application.
* **3.1.2.** The system shall have backend with Django Python or Spring Boot Java.
* **3.1.3.** The system shall use a relational database such as MySQL to store data such as user, space and discussions.

### <a name="3-2-Integration"></a> 3.2. Integration
* **3.2.1.**  The system shall utilize Wikidata as data source.
