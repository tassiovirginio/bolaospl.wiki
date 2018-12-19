The Product Requirements Specification was defined based in the Project's Feature Model, which describes the functional requirements and non-functional requirements, as well as the related features:

### **Functional Requirements (F) e Non-Functional Requirements (NF)**: 

**F1 - Register user**: The system must allow the user's self-registration.

**Related Features**: Base; UserRegistration; RecoverPassword; Database.

* **NF1.1:** User Authentication 
  * **Restriction**: Authentication in the system is done by email and password.
  * **Category**: Safety

* **NF1.2:** Number of users
  * **Restriction**: The system should allow an unlimited number of users.
  * **Category**: Performance

* **NF1.3:** User Identification 
  * **Restriction**: When using the system the user will be identified by her e-mail.
  * **Category**: Business

* **NF1.4:** Recover Password 
  * **Restriction**: The system should allow the user to recover his password.
  * **Category**: Safety


 
**F2 - Register Sweepstake's Group Members**: The system must allow a user to be able to create a group of members to form a Sweepstake.

**Related Features**: Sweepstake's; Members.

* **NF2.1:** Access control  
  * **Restriction**: To create the user group, the user must be authenticated.
  * **Category**: Safety

* **NF2.2:** Identification of the User group  
  * **Restriction**: The user group must be identified by a name.
  * **Category**: Business


**F3 - Create Sweepstakes**: The system should allow the creation of a Sweepstakes, which is a game for betting in group for a single or a set of game(s).

**Related Features**: Sweepstakes; Members; Betting.

* **NF3.1:** Access control 
  * **Restriction**: To create Sweepstakes, the user must be authenticated.
  * **Category**: Safety

* **NF3.2:** Have a group of users  
  * **Restriction**: Sweepstakes can only be created after a user group is created or assigned. A Sweepstake must belong to a group of users.
  * **Category**: Business

* **NF3.3:** User Identification
  * **Restriction**: Each user must be identified in a Sweepstake by their login (nickname).
  * **Category**: Business

* **NF3.4:** Sweepstakes Closing
  * **Restriction**: The Sweepstake user must define the date and time of the closing. Then, the system will automatically close the game according to data-informed.
  * **Category**: Business


**F4 - Invite Members**: The system must allow users to be invited to participate in Sweepstake. The user with invitation permissions is called promoter.

* **NF4.1:**  Invitation sending
  * **Restriction**: The invitation to participate in the promotion must be sent by e-mail.
  * **Category**: Business.


**F5 - Receive invitations**: The system should allow users to request participation in a Sweepstakes.

* **NF5.1:**  Receiving invitation
  * **Restriction**: A user must receive an invitation by e-mail to participate in a Sweepstake.
  * **Category**: Business.

* **NF5.2:**  Invitation Authorization
  * **Restriction**: The owner of a Sweepstake should see the invitations received and a button call can authorize or deny user participation.
  * **Category**: Interface.


**F6 - Register Betting**: The system must allow the user to make their betting on Sweepstakes.

**Related Features**: Sweepstake; Betting.

* **NF6.1:**  Access control
  * **Restriction**: To bet, the user must be authenticated.
  * **Category**: Safety

* **NF6.2:**  Betting Type
  * **Restriction**: The bettor can do his Betting in two ways: by Winner team and/or Scoreboard.
  * **Category**: Business.

* **NF6.3:**  Betting Closing
  * **Restriction**: The user may not be able for Betting after Sweepstake is closed.
  * **Category**: Safety.


**F7 - Register Championships**: The system must be a database with the Championships, so Sweepstakes are created for them.

**Related Features**: Championships.

* **NF7.1:**  Access control
  * **Restriction**: To register Championships, the user must be authenticated.
  * **Category**: Safety

* **NF7.2:**  Import Data
  * **Restriction**: The system must be able to import championship data from the available database.
  * **Category**: Implementation


**F8 - Generate Sweepstakes Result**: The system must generate the Sweepstake Result.

**Related Features**: Sweepstakes.

* **NF8.1:**  Result Data
  * **Restriction**: The result of the Sweepstake will be based in the Betting page after the game is closed.
  * **Category**: Business.


**F9 - Generate Ranking**: The system should generate the Winner Ranking.

**Related Features**: Ranking; Sweepstakes.

* **NF9.1:**  Ranking Type
  * **Restriction**: The Ranking can be to specific to Sweepstake and/or General (a set of Sweepstakes).
  * **Category**: Business.


**F10 - Manage Awards**: The system must manage the Sweepstakes Awards form.

* **NF10.1:**  Awards Type
  * **Restriction**: The Awards can be Online, made by a financial module manager of the Contribution by sweepstakes player in each game. Or, Offline, when the receipt of the Awards is not done via the system.
  * **Category**: Business.
