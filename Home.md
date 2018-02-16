Welcome to the DialOut wiki!

Alexa architecture

Actors in the Alexa Interaction

### Alexa Device
* Located on private network
* Communicates with the Alexa Service (only?)
* May stream audio indirectly through the Alexa Service (e.g. can't stream from a URL on the private network)

### Alexa Service
* Where the Alexa device registers
* Where voice input gets sent for processing
* This is where the 'skills' reside
* Skill: Talks to Authorisation Server for Linked skills
* Skill: Talks to Skill App Server 

### Authorisation Server
* Is used by Alexa (per Skill) to Link a skill to a authorised User
* Can be any Web Service than support OAUTH, (e.g. Auth0 or any hosted web service)

### Skill Application Server
* Can be anywhere that is directly accessible, not behind firewall/authorisation 
  (e.g. AWS lambda, webkit, any hosted web service), could be on private network, but has to be open
* Hosts the skills application code, provides response to Skill requests
* Can talk to any web service
* Has session data to provide short term stateful information
* Can use session data and Linked account information for longer term stateful information
* Communicates with Alexa Service to send response to the Alexa Device
* (can) Communicate with Authorisation Server to get User Info
* (can) Communication with another User Application Server to get User Info, if it uses the same Authorisation Server?

### User Application Server
* Backend API provides User Data about Authenticated User if provided with Authorisation Token
* Frontend provides user access to User Data if user can login using the details validated by Authorisation Server
* Communicates with Authorisation Server to validate backend API Tokens and Frontend Client credentials.

### Private Server
* Server on a private network accessed via firewall some sort of Authorisation
* Could use same authorisation as User?
* Is a proxy for other (logical) services/devices in the private network
* If using Authorisation Server this could control access via scope?
* Other services include: Asterisk PBX, PVR (e.g. MythTV), Media Server (music library), Home automation

