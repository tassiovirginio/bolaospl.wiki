The requirements specification was defined based on Figure 1: Feature Model of the SISBOLAO Project, describing the functional requirements and non-functional requirements, and related features:

### **Functional Requirements (F) e Non-Functional Requirements (NF)**: 

**F1 - Register user**: The system must allow the user's self-registration.

**Related Features**: 

* **NF1.1:** User Authentication 
  * **Restriction**: Authentication in the system is done by your email + password.
  * **Category**: Safety

* **NF1.2:** Number of users
  * **Restriction**: The system should allow an unlimited number of users.
  * **Category**: Performance

* **NF1.3:** User Identification 
  * **Restriction**: When using the system the user will be identified by his nickname.
  * **Category**: Business

* **NF1.4:** Recover Password 
  * **Restriction**: The system should allow the user to recover their password.
  * **Category**: Safety


 
**F2 - Register Sweepstakes Member Group**: The system must allow a user to create a group of members to form a Sweepstakes.

**Related Features**: 

* **NF2.1:** Access control  
  * **Restriction**: To create the user group, the user must be authenticated.
  * **Category**: Safety

* **NF2.2:** Identification of the User group  
  * **Restriction**: The user group must be identified by a name.
  * **Category**: Business


**F3 - Create Sweepstakes**: The system should allow the creation of a Create Sweepstakes, this being a set of people who bet on a result of a game.

**Related Features**: Sweepstakes; Awards; Login.

* **NF3.1:** Access control 
  * **Restriction**: To create Sweepstakes, the user must be authenticated.
  * **Category**: Safety

* **NF3.2:** Have a group of users  
  * **Restriction**: A Sweepstakes can only be created after a user group is created. A Sweepstakes must belong to a group of users.
  * **Category**: Business

* **NF3.3:** User Identification
  * **Restriction**: Each user must be identified in a Sweepstake by their login (nickname).
  * **Category**: Business

* **NF3.4:** Sweepstakes Closing
  * **Restriction**: The Sweepstakes user must define the date and time of the sweepstakes' registration. Then, the closing done automatically by the system based on these data.
  * **Category**: Business


**F4 - Invite Members**: The system must allow the promoter to invite other users to participate in Sweepstakes.

**Related Features**: 

* **NF4.1:**  Invitation sending
  * **Restriction**: The invitation to participate in the promotion must be sent by e-mail.
  * **Category**: Business.


**F5 - Receive invitations**: The system should allow users to request participation in a Sweepstakes.

**Related Features**: 

* **NF5.1:**  Receiving invitation
  * **Restriction**: You must receive an invitation to participate in Sweepstakes by e-mail.
  * **Category**: Business.

* **NF5.2:**  Invitation Authorization
  * **Restriction**: The owner of Sweepstakes should see a screen with invitations received and a button to authorize or deny user participation.
  * **Category**: Interface.


**F6 - Register Betting**: The system must allow the user to make their betting on Sweepstakes.

**Related Features**: 

* **NF6.1:**  Access control
  * **Restriction**: To register betting, the user must be authenticated.
  * **Category**: Safety

* **NF6.2:**  Betting Type
  * **Restriction**: The user can do his Betting in two ways: by Winner and / or Scoreboard..
  * **Category**: Business.

* **NF6.3:**  Betting Closing
  * **Restriction**: The user may not be able to Betting after Sweepstakes is closed by Owner of Sweepstakes..
  * **Category**: Safety.


**F7 - Register Championships**: The system must be a database with the Championships, so Sweepstakes are created from them.

**Related Features**: 

* **NF7.1:**  Access control
  * **Restriction**: To register Championships, the user must be authenticated.
  * **Category**: Safety

* **NF7.2:**  Import Data
  * **Restriction**: The system must be able to import championship data from the available databases.
  * **Category**: Implementation


**F8 - Generate Sweepstakes Result**: The system must generate the Sweepstakes Result.

**Related Features**: 

* **NF8.1:**  Result Data
  * **Restriction**: The result of the Sweepstakes will be based on the Betting made by the Sweepstakes player.
  * **Category**: Business.


**F9 - Generate Ranking**: The system should generate the Winner Ranking.

**Related Features**: 

* **NF9.1:**  Ranking Type
  * **Restriction**: The Ranking can be specific to Sweepstakes and / or General (a set of Sweepstakes).
  * **Category**: Business.


**F10 - Manage Awards**: The system must manage the Sweepstakes Awards form.

**Related Features**: 

* **NF10.1:**  Awards Type
  * **Restriction**: The Awards can be Online, made by a financial module manager of the Contribution by sweepstakes player in each game. Or, Offline, when the receipt of the Awards is not done via the system.
  * **Category**: Business.
