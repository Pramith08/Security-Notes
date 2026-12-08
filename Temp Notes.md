**Security Controls:**

\- Security controls are safeguards, countermeasures, or policies designed to protect data, infrastructure, physical assets, and information systems against threats and vulnerabilities.

\- They help preserve the CIA triad



\- Categories:

&#x09;- Technical:

&#x09;	- Controls implemented using systems

&#x09;	- Eg: Firewall

&#x09;- Managerial:

&#x09;	- Admin controls or set of policies and standard operating procedures.

&#x09;	- Eg: Security policy in a organization

&#x09;- Operational:

&#x09;	- Control implemented using human or by the humans.

&#x09;	- Eg: Guard Shack checking badges, involves humans to check the IDs.

&#x09;- Physical:

&#x09;	- Controls that use physical items to limit access.

&#x09;	-Eg: Locks, fences.

\- Types:

&#x09;- Preventive Controls:

&#x09;	- Control that limit access to something.

&#x09;	- Eg: Firewall or Guard Shack checking badges, It limits access unless you are allowed.

&#x09;- Deterrent:

&#x09;	- A warning to intrusion attempt.

&#x09;	- Might not directly block it, it discourages any kind of intrusion attempt.

&#x09;	- Eg: Splash Screen, warning signs, front desk.

&#x09;- Detective:

&#x09;	- Control that identifies a intrusion attempt and log it.

&#x09;	- May not necessarily prevent it.

&#x09;	- Eg: System logs, weekly reviewing login reports  security patrolling the property, motion detectors.

&#x09;- Corrective:

&#x09;	- Applying a control attempt to evade a intrusion event after identifying it.

&#x09;	- Used to continue operate with minimal damage or downtime.

&#x09;	- Eg: Backup recovery, Policies to follow during security incident, contact Police to criminal activity, Fire extinguisher.

&#x09;- Compensating:

&#x09;	- Any temporary fix that helps to keep the system running safely until the actual system is fixed totally.

&#x09;	- Used in case where the existing controls aren't sufficient.

&#x09;	- Eg: Temp Firewall till a patch is released, Separating duties until fix, multiple security personal, Backup generators.

&#x09;- Directive Control:

&#x09;	- A set of policies that are intent to act as a guide or mandate specific behaviors to ensure security.

&#x09;	- Eg: Maintaining separate folders for important information, Security policies, Security training for workers, Physical Sign "Authorized personal only".



**CIA Triad:**

\- AIC Triad.

\- Fundamental of security.

&#x09;- Confidentiality:

&#x09;	- Prevent disclosure of information to unauthorized individuals.

&#x09;	- Encryption:

&#x09;		- Encode data before sending.

&#x09;	- Access Control:

&#x09;	- Authentication:

&#x09;		- 2FA

&#x09;		- MFA

&#x09;- Integrity:

&#x09;	- Data cannot be modified from origin to destination.

&#x09;	- Hashing:

&#x09;		- Any modification to the data would be identified by using Hashing.

&#x09;	- Digital Signature.

&#x09;	- Certificates:

&#x09;		- Combined with digital signature to verify.

&#x09;	- Non-Repudiation:

&#x09;		- Proof of integrity.

&#x09;- Availability:

&#x09;	- Systems and networks should be up and running all time.

&#x09;	- Info is accessible to authorized users.

&#x09;	- Redundancy.

&#x09;	- Fault tolerance - Backup

&#x09;	- Patching - maintaining and updating.





**Non-Repudiation:**

\- You can't deny what you've said or sent.

\- Signed contacts has signature that say who signed the contracts, and they cant deny them, and other see them and verify it.

\- Proof of Integrity:

&#x09;- Any data that has been received, we can verify that it is the same data that has been sent.

&#x09;- It can be confirmed by using hash:

&#x09;	- A Hash is a short string of text.

&#x09;	- It can be a message digest or a fingerprint.

&#x09;	- Change one character of the data, the hash will totally be different.

&#x09;		- If the data changes, the hash is different.

&#x09;		- If the person change, the fingerprint is different.

&#x09;	- If hash is different, the integrity of compromised.

&#x09;	- Hash doesn't necessarily say if the sender is different, it only says if the data is unchanged or not.

&#x09;- To improve integrity, we have proof of origin, adding authentication or non-repudiation to maintain integrity.

\- Proof of Origin:

&#x09;-Verifying the person that send the data.

&#x09;- Adding authentication to verify the source of the message.

&#x09;- Adding non-repudiation:

&#x09;	- It makes sure that the signature isn't fake.

&#x09;	- Using Digital Signature ensures non-repudiation.

&#x09;	- Signing Digitally:

&#x09;		- Sign with private key, send the info, verify with public key.

&#x09;		- If both matches, integrity is maintained.

&#x09;		- Any change to the message will invalidate the digital signature.



**AAA Framework:**

\- Authentication, Authorization and Accounting.

\- Before all these, we have to Identify who the user is. So Identification comes first.

\- Identification:

&#x09;- Identify who you claim to be.

\- Authentication:

&#x09;- Prove who you say you are.

&#x09;- Generally providing any credentials such as password and usernames.

&#x09;- The user credentials are sent to the next server.

\- Authorization:

&#x09;- It tell what sort of access you have.

&#x09;- Based on Identification and Authentication, Authorization tell what access you have.

\- Accounting:

&#x09;- Every security system should have a log of what happened.

&#x09;- It records the login time, what are the data sent and received and what is the logout time is.

\- Authenticating People:

&#x09;- Include Diagram screenshot - 1.

&#x09;- First the client sends the credentials to the firewall or VPN Concentrator.

&#x09;- The credentials is sent to the AAA Server for validation.

&#x09;- AAA Server goes through Authentication, Authorization and Accounting process and gives out its output.

&#x09;- If the credentials are valid, it gives access to the Internal File Server, else it denies the request.

\- Authenticating Systems:

&#x09;- Generally a system admin might have to manage many devices which they might not see.

&#x09;- In a organization, A system might not type password on its own, so we might not store one in it.

&#x09;- Instead we put a digitally signed certificate on the device to authenticate the device itself to the internal systems.

&#x09;- This digitally certificate is provided by Certificate Authority (CA).

\- Certificate Authority:

&#x09;- Every organization has a certificate authority (CA), or most maintain their own CAs.

&#x09;- The organization create a certificate using CA and signs the certificate digitally within the organization's CA.

&#x09;- The digitally signed certificate can be now included in any device as a authentication factor.

&#x09;- The CA's certificate is used to validate the certificate created for any device.

&#x09;- This process is called as Certificate based Authentication. (Include diagram screenshot - 2).

\- Authorization Model:

&#x09;- Now that the user is authenticated, we should see what all the user should have access too.

&#x09;- Certain individual should have access to the whole organization, while some should have limited access.

&#x09;- An company has multiple individuals that should have same level of access.

&#x09;- Instead of taking every single individual and assigning all the access they need. We use Authorization Model.

&#x09;- We assign an authorization model with certain set of permissions and access and we assign this authorization model to the set of users that should have the same level of access.

&#x09;- Eg: Shipping and Receiving is the authorization model and it gives access to "creating shipping labels, track shipment, view shiping reports".

&#x09;- Include screenshot - 3,4 and 5 where ever it is needed under "Authorization Model".

&#x09;- Why it helps:

&#x09;	- Reduces Complexity.

&#x09;	- Creates simple relation between the user and the resources.

&#x09;	- Easy to understand the access, permissions and authorization.

&#x09;	- Support any number of user or resources.

&#x09;

**Gap Analysis:**

\- It is a study of where we are and where we would like to be.

\- In any organization, they perform gap analysis frequently in order to understand what security is needed in the future and what needs to be updated.

\- It involves lot of research, resources and lot of things to consider to put a plan from where we are and where we are going.

\- Choosing the framework:

&#x09;- It is always good to have baselines which gives an idea on goals and where we are and to where we should improve.

&#x09;- There may be a internal set of goals or some baselines are standardized for certain organizations.

&#x09;- Example: Diagram Included the baseline example (Screenshot - 1).

\- Baselines involve:

&#x09;- Evaluating People:

&#x09;	- Analysis on the people working in the organization.

&#x09;	- It involves:

&#x09;		- Their formal experience.

&#x09;		- Current training they have.

&#x09;		- Knowledge on security policies and procedures.

&#x09;- Evaluating Process:

&#x09;	- Even with the right people, we should see if we are following the right processes for IT security

&#x09;	- It includes:

&#x09;		- Research on existing IT systems.

&#x09;		- Evaluating existing  central security policies and procedures.

\- Compare and Contrast:

&#x09;- To begin with, Gap Analysis starts with comparing the existing systems.

&#x09;- It involves identifying weaknesses on the systems.

&#x09;- Finding the compensating way to overcome the weakness, along with the most effective process to solve the weakness.

&#x09;- A detailed analysis will give out the following:

&#x09;	- Examining the broad security categories.

&#x09;	- Breaking those broad security categories into small segments to begin with.

&#x09;- Example of detailed analysis (screenshot - 2).

\- Analysis and report:

&#x09;- Once all the data that has been grathered from evaluating processes, device, people, etc. we need to create a detailed documents that summarises everything we have discovered.

&#x09;- It should have a final comparison on:

&#x09;	- Detailed baseline objectives.

&#x09;	- A clean view of the current state.

&#x09;	- Detailed goal state.

&#x09;- We should also include a clean path from the current security state to the end goal.

&#x09;- This path certainly include lot of time, money and lot of changes on control and the organisation itself.

&#x09;- Finally with all these, the Final Report contains:

&#x09;	- A formal description of the current seucirty state.

&#x09;	- A clear pathway to reach the goal.

&#x09;	- Extensive details on everything to reach the goal state.

&#x09;	- Recommendations to meet the baselines.

&#x09;- Example of gap analysis report (screenshot 3):

&#x09;	- Green - Meeting the baseline.

&#x09;	- Yellow - Mid point to the baseline.

&#x09;	- Red - bad, need more concentration.



Zero Trust:

\- In many old networks, once you are through the firewall, the network is open. Users can hop from system to system without any checks.

\- There were few security controls that not only allows authorized users to move but also non-authorized users or malicious software to do the same.

\- This is where Zero Trust comes it. You have to authenticate or prove yourself each time you want to gain access of any resource.

\- Many security administrators are changing to Zero Trust networks to avoid un-authorized users.

&#x09;- This applies to each device, user and processes in the network.

\- With zero trust, nothing is trusted and each time you are subject to some check to authenticate.

&#x09;- This might include: Implementing these would help maintain Zero Trust environment.

&#x09;	- Multi-factor Auth

&#x09;	- Encryption

&#x09;	- System Controls

&#x09;	- Additional firewalls, monitoring and analysis.

\- Functional Planes of Operation:

&#x09;- To implement zero trust, we have to break the whole network into 2 functional planes of operation.

&#x09;- This applied to physical, virtual and cloud components.

&#x09;- Data Plane:

&#x09;	- It is the one that is actually performing any security process.

&#x09;	- It may be a switch, router or firewall that is processing frames, packets and network data.

&#x09;	- It is used in processing, translating or anything else that helps move data from one part of the network to another.

&#x09;- Control Plane:

&#x09;	- All the data moves needs a control, this is where control plane steps in.

&#x09;	- Manage all the actions of the data plane.

&#x09;	- Configuring policies and procedures for a device and how a packet should be forwarded in the network.

&#x09;	- Firewall rule in a routing table or understanding how Network address translation should be handled you are configuring in the control plane.

&#x09;- Include a diagram on physical device showing control and data plane (screenshot - 1).

\- Controlling the Trust:

&#x09;- For zero trust, we not only need to implement security controls, we have to analyze it.

&#x09;- One way to analyze it is by implementing the following:

&#x09;	- Adaptive Identity:

&#x09;		- Examining the identity of the user and applying security controls based on the info gathered from the authentication process.

&#x09;		- We might have to  multiple risk factors:

&#x09;			- consider the source, the requested resources, location, type of connection, IP address etc.

&#x09;			- consider the relationship for the user to the organization.

&#x09;		- By considering all the info gathered from the authentication process, we implement the stronger security controls and making the authentication even more secure, if needed.

&#x09;	- Threat scope reduction:

&#x09;		- Limiting multiple entry points to the network.

&#x09;		- No giving access everywhere, and by limiting access to just internal networks or connection via VPN.

&#x09;	- Policy-Driven Access Control:

&#x09;		- With all the info from adaptive identity, examine it to create policy driven access control.

&#x09;		- It examines all the data points and decides what type of authentication should be used.

&#x09;	- Security Zones:

&#x09;		- Analyzing where the user is connecting from.

&#x09;		- Broad Categorization users by where they are coming from and where they are going to.

&#x09;			- Ex: Trusted or Untrusted, Marketing Team, IT Team, HR Team.

&#x09;		- Using these zones may be helpful in denying access directly.

&#x09;			- Ex: Deny access automatically if someone from untrusted zone tries to access trusted zone.

&#x09;		- Can be used to implicit trust.

&#x09;			- Ex: Someone is trusted should be allowed to internal network, because they are in trusted zone.

&#x09;		- Attach the screenshot - 2.

&#x09;	- Policy Enforcement Point:

&#x09;		- Gate keeper.

&#x09;		- Allows, Denys, monitor or terminate connections based on set of rules and policies set in the network.

&#x09;		- Can consist of multiple network components working together.

&#x09;		- Attach screenshot - 3.

&#x09;		- It doesn't directly provide the decision itself, instead it sends the traffic to the Policy Decision Point.

&#x09;	- Policy Decision Point:

&#x09;		- It is responsible for making the authentication decision.

&#x09;		- It contains 2 components:

&#x09;			- Policy Engine:

&#x09;				- Examines each access based on the preset policies and other info sources.

&#x09;				- It grants, denies or revokes the access.

&#x09;			- Policy Administrator:

&#x09;				- It takes the decision from the policy engine and forwards it to the Policy Enforcement Point.

&#x09;				- There may be tokens, credentials that are created in the Policy Engine, they are sent to the PEP by the Policy Administrator.

&#x09;		- Include Screenshot - 4:

\- Whole Zero Trust Across Planes:

&#x09;	- Whole Architecture Diagram.

&#x09;	- Screenshot - 5.



Physical Security:

\- Maintaining security using physical things.

\- It includes:

&#x09;- Barricades / Bollards:

&#x09;	- Limits physical Breaches.

&#x09;- Access Control Vestibules:

&#x09;	- A room that has 2 doors with a security personal.

&#x09;	- Opening one door locks the other door. Only one personal is allowed at once.

&#x09;	- Certain areas security personal is required to check the person entering and requires a temporary access card from the security personal to enter the other room.

&#x09;- Fences:

&#x09;	- Must be robust.

&#x09;	- Prevent climbing.

&#x09;- Surveillance:

&#x09;	- May be multiple security personal patrolling.

&#x09;	- multiple CCTV (may have motion detection and Object detection).

&#x09;- Guards and Access Badges:

&#x09;	- Front Desk has 2 personal minimize the exposure of attack.

&#x09;	- Validate the ID of the Employee.

&#x09;	- Badge readers logs every entry made with the ID.

&#x09;- Lighting:

&#x09;	- More light more security. Easier to see when well lit.

&#x09;	- Important for facial recognition.

&#x09;- Sensors:

&#x09;	- Infrared:

&#x09;		- Used in motion detectors both in light and in dark.

&#x09;	- Pressure:

&#x09;	- Microwave:

&#x09;		- Used to detect movement in large area.

&#x09;	- Ultrasonic:

&#x09;		- Detect motion, collision detection.



Deception and Disruption:

\- Honeypot:

&#x09;- Fake system setup somewhere in the network to look like real one and to attract attackers.

&#x09;- Virtual world system.

&#x09;- Act a interesting recon to learn what attackers are doing after gaining access.

\- Honeynet:

&#x09;- A networks of multiple honeypots that is setup to look like real one.

&#x09;- May include servers, workstations, routers, switches, firewalls, etc.

\- Honeyfiles:

&#x09;- Bait files such as "password.txt" containing fake credentials.

&#x09;- When opened sends an alert that the file is accessed, showing the system is compromised.

\- Honeytokens:

&#x09;- Similar to honeyfiles, but it is a token or API credentials or browser cookies.

&#x09;- When used alerts pop up exposing who posts it.



Change Management:

\- In an organization, there are thousands of computers, one single change can affect multiple networks and computers.

\- In an large organization, to make a change in a network, a router or a firewall, we should go through a formal process to ensure that change works properly and doesn't lead to any downtime in a company.

\- Should have frequent updates. Less updates less secure. Ex: Microsoft updates their system constantly.

\- Formal Change Control Process:

&#x09;- A formal process for making updates (software upgrades, patches, firewall/router changes) to prevent system downtime, confusion, and operational mistakes across an organization.

&#x09;- Lets say that whoever in the company makes changes anytime they want without prior intimation, that change may lead to problems with applications running properly or may run into inconsistencies.

&#x09;- It Should have a clear policy that includes:

&#x09;	- Frequency of changes or updates.

&#x09;	- Duration of the update.

&#x09;	- Installation Procedure.

&#x09;	- Backups.

&#x09;	- Rollback Procedures.

&#x09;- Almost every company has their own formal change control process that makes it easy to make changes in their organization.

&#x09;- If a company doesn't have a change control process, its very hard to make changes or implement any changes in this corporate culture.

\- Change Control Process:

&#x09;- We have this process, so have we can avoid downtime, any confusion and no mistakes are being made during the change.

&#x09;- It includes the following:

&#x09;	- Change Approval Process:

&#x09;		- Fill out a change request form and document it.

&#x09;			- It includes all the stand information provided to the central committee.

&#x09;		- Determine what is the purpose of the change.

&#x09;		- Identify and understand the scope of the change.

&#x09;		- Scheduling a date, time and the duration of the change.

&#x09;		- Analyze the risk and impact with the change.

&#x09;		- Approval from the change control board will all the above information.

&#x09;		- End-users feedback and acceptance after the change has been implemented.

&#x09;	- Ownership:

&#x09;		- Change Control Process starts with the owners of the organization who wants to make the changes.

&#x09;		- Their neither control the changes nor make the changes by themselves. Instead they manage the process happening.

&#x09;		- Owners are kept informed on the progress of the changes made, and their are responsible to test the system for any malfunction before making the changes.

&#x09;	- Stakeholders:

&#x09;		- Actual individuals or departments affected by the changes made.

&#x09;		- IT team should research and identify every single stakeholders and include before planning the changes.

&#x09;	- Impact Analysis:

&#x09;		- Determine the risk value - High, Mid or Low.

&#x09;		- Risk can be 2 types:

&#x09;			- Risks with NOT making the change.

&#x09;				- Security Vulnerability.

&#x09;				- Application unavailability.

&#x09;				- Unexpected downtime for other stakeholders or secondary services depending on the primary application.

&#x09;			- Risks after making the change

&#x09;				- The 'fix' doesn't solve the actual problem.

&#x09;				- The 'fix' breaks some other component.

&#x09;				- OS failures or Bugs in the fix.

&#x09;				- Should maintain backups incase the fix corrupts the whole system (Data Corruption).

&#x09;	- Testing:

&#x09;		- Lot of testing should be made to each component that is undergoing the change before pushing the change on the production environment.

&#x09;		- Sandbox Testing Environment:

&#x09;			- A technologically safe space that replicates the actual production environment.

&#x09;			- Implement the change, try to upgrade, apply the patch if something breaks.

&#x09;			- Test backups and backup plans incase something breaks.

&#x09;			- Document everything.

&#x09;	- Backout Plan

&#x09;	- Maintenance Window:

&#x09;		- Very important part of the control proses and Finding time to implement the change is the difficult part.

&#x09;		- A potential downtime of any application may affect a large part of the production environment.

&#x09;		- Overnight update or early open update is the better time to update the systems.

\- Standard Operating Procedures:

&#x09;- Change control process is critical for a organization.

&#x09;- An organization should be a well documented process of the change, so that any part of the company can read and understand it.

&#x09;- It should be included in the Standard Operating Procedures and cannot be modified without approval.

&#x09;- Constant updates should be made to the Change Control Process itself to make it efficient.



Technical Change Management:

\- Putting the change management plan into action or viewing change management on technical team's perspective.

\- Eg: A technical person has been assigned to make Allow/Deny List.

&#x09;- Any application can be dangerous, it can be a malware, it can have vulnerabilities. Hence we need to create a allow or deny list.

&#x09;- Security policies can controls apps execution using these allow and deny list.

&#x09;- Allow List:

&#x09;	- Nothing is allowed unless it is approved.

&#x09;- Deny List:

&#x09;	- Nothing on the deny list is approved to be executed.

\- Restricted Activities:

&#x09;- Scope of the change:

&#x09;	- It is very important before performing any change.

&#x09;	- It defines which components are covered under the change.

&#x09;- We should get approval to make any changes.

&#x09;- A change approval isn't a permission to make any change. It is very specific.

&#x09;- Any changes other than the components in the change approval list isn't allowed.

&#x09;- However, in certain case, the scope of the change approval needs to be expanded. Eg: During a update on any system, there may be a requirement to change the configs of the system, which might not be approved.

&#x09;	- We need to perform those changes to the config to make the update work. In such case we need to make additional changes or expand the scope of the change. It is done only when needed.

&#x09;	- It isn't possible to come up with all the possible outcomes.

&#x09;- To overcome this, we need to have a well documented change control process, which has all the step involved for the change.

\- Downtime:

&#x09;- While making any changes during uptime, there may be unavailability to certain services. That may disrupt the change process.

&#x09;- Hence, all the changes are performed during the non-production hours. To ensure there are no downtime or crashes.

&#x09;- To prevent downtime, Switching to secondary system, updating the primary, switch back the primary.

&#x09;- Should automate the switching process.

&#x09;- While the updated primary faces any issues, switch back to the un-updated clean secondary and fix primary and switch back again.

&#x09;- There should always be a backout plan.

&#x09;- If the downtime is schedules, everyone should be notified about it via email or calendar updates.

&#x09;- so overall -> the primary should be updated, tested and switch back to the updated primary and look for any crashes and update the secondary if the primary is working fine.

\- Restart:

&#x09;- One thing to do before bring the system back online is to reboot the system.

&#x09;- They may be required by the change or update itself, or should be done to check any crashes.

&#x09;- They also proves that the changes are stable during a power cycle or power outage.

&#x09;- certain requires rebooting of small services, which is fast, certain require the whole thing to be restarted.

&#x09;- In few cases, the whole application should be shutdown, for that all users should be notified to save the services, logout completely, and then restart should be done and launch it again.

\- Legacy System:

&#x09;- Application that we unchanged and kept running for years.

&#x09;- No support available.

&#x09;- While updating such application, keep backup, face the fear of loosing and document the changes.

&#x09;- Which allows to understand the system and keep documented changes for future workers.

&#x09;- It may not be as complex as you think. Become the expert.

&#x09;- This may be specific complex process or policies and procedural needs to be followed to update such system.

\- Dependencies:

&#x09;- There may be systems depending on other systems. To update system A, we need to update system B.

&#x09;- They can be active services, libraries.

&#x09;- Modifying one component, needs changes or reboots in multiple components.

&#x09;- Dependencies may not be on the same system itself. Eg: Updating a firewall software, may require you to update the firewall itself in multiple systems.

\- Documentation:

&#x09;- Documentation may get outdated quickly. Hence we need change management process for the documentation itself.

&#x09;- This include:

&#x09;	- Diagrams.

&#x09;	- IP addresses and Network Configurations.

&#x09;	- New systems may require new Policies and Procedurals.

\- Version Control:

&#x09;- Track and keep record of all changes and configurations of data over time with backups.

&#x09;- Help in roll back procedures.

&#x09;- Keep track of many versions of configs, OS patches.

&#x09;- May use inbuild version control or third party version control.



Public Key Infrastructure (PKI):

\- It is a combination of policies, procedurals, H/w, S/w and people to create, distribute, manage, store and revoke digital signature.

\- It involves lot of planning on what encryption and methods to be used within a company.

\- It acts a layer of trust what a company has. It is a certificate in conjunction with a certificate authority to prove an individual that who they say are.

\- Symmetric encryption:

&#x09;- Same key used to encrypt and decrypt the data (Symmetric Key).

&#x09;- The process is also called as Secret Key Algorithm.

&#x09;- The key is also called as Shared Key.

&#x09;- Has scalability problems, had to manage keys shared between multiple personals if there are more than 10 keys shared between them.

&#x09;- Very fast, simple than asymmetric encryption and often combined with asymmetric encryption.

\- Asymmetric encryption:

&#x09;- Encryption with one key (Public Key) and decryption with other key (Private Key).

&#x09;- Both keys are mathematically related and create together.

&#x09;- Private key has access to only one person, while public is available to public.

&#x09;- This method involves 2 or more keys.

&#x09;- Private key is the only key that decrypts the data encrypted by the public key, its cannot be dont vice-versa. Cannot reverse engineer public key to get private key.

&#x09;- Key-Pair Generation:

&#x09;	- Screenshot 1.

&#x09;	- It involves:

&#x09;		- Randomization.

&#x09;		- Large Prime Numbers.

&#x09;		- Lot of math or cryptography.

&#x09;	- Everyone holds the public key.

&#x09;		- Only a specific owner owns the private key of the public key.

&#x09;- Mechanism:

&#x09;	- Screenshot 2.

&#x09;	- Bob needs to send a confidential data to Alice. Bob does not send the plain text directly, instead

&#x09;	- Bob encrypts the plain text(data in plain text) using alice's public key resulting in a cipher text and sends the cipher text to Alice.

&#x09;	- The cipher text can only be decripted using Alice's private key, as it is created using Alice's public key.

&#x09;	- Alice decripts the cipher text using her private key, receiving the plain text.

\- Key Escrow:

&#x09;- In an organization, we have lot of keys to handle. To overcome this.

&#x09;- Every organization has their own 3rd party who they give their private keys to handle.

&#x09;- If they decide to not involve a 3rd party, the organization can create a Key Escrow, which acts as a vault to store all the private keys and handle it.

&#x09;- Ever is a user leaves the company, the data encrypted by that user should be handled using their private key, so the user's key is stored in that key escrow, and can be used ever after the user leaves the company.

&#x09;- This can also be possible in Legimitate Business Arrangement, every organisation will need to handle their parter's data, so that key can be stored in the key escrow and used when needed.

&#x09;- Controversial?

&#x09;	- Yes, but it is required, cannot be avoided.



Encryption Data:

\- Encrypted Stored Data

&#x09;- Encrypting Data at rest.

&#x09;- Full Disk Encryption or Volume Encryption.

&#x09;	- This means to encrypt all the data in the disk. Ex: SSDs, Hard drives, etc.

&#x09;	- Windows used BitLocker, and MacOS used FileVault.

&#x09;- File Encryption.

&#x09;	- This encrypt a specific file or files in a specific folder.

&#x09;	- Windows used EFS (Encrypting File System), and other OS has many third-party utilities.

\- Database Encryption:

&#x09;- Companies stores data in a database, and that whole database needs to be protected using encryption.

&#x09;- Screenshot 1.

&#x09;- Transparent Encryption.

&#x09;	- Encryption whole database using symmetric key encryption.

&#x09;	- Everytime you need to access a data, you need to decrypt and search.

&#x09;	- Screenshot 2.

&#x09;- Record-level Encryption.

&#x09;	- Encryption essential individual columns using separate symmetric key.

&#x09;	- helpful when you need a specific data, and search for the ID and retrieve it.

&#x09;	- Screenshot 3.

\- Transport Encryption:

&#x09;- Protecting data traversing the network.

&#x09;- Screenshot 4.

&#x09;- Encrypting the application:

&#x09;	- Browsers using HTTPS to communicate.

&#x09;- VPN:

&#x09;	- Encrypting all the data regardless of the application used.

&#x09;	- Client-based VPN using SSL/TLS.

&#x09;	- Site-to-Site Based VPN using IPsec.

\- Encryption Algorithms:

&#x09;- Before building or establishing connecting between applications, a common and suitable encryption algorithm must be selected.

&#x09;- Cant encrypt with one encryption algo and decrypt with other.

&#x09;- Both should decide on one algorithm.

&#x09;	- hidden from the end-user.

&#x09;- Advantage and Dis-Advantages vary based on the algorithm used.

&#x09;- EX: DES and AES algorithm. 

&#x09;	- Screenshot 5.

&#x09;	- DES is much simpler when compared to AES.

&#x09;	- AES have different key lengths - 128, 192 and 256 bits.

&#x09;- Cryptographic Keys:

&#x09;	- All encryption algorithm is open-source, we can learn the exact math used in the algorithm.

&#x09;	- Except we cant see the cryptographic key used, or reverse-engineer the key used in the algorithm, and cannot decrypt either unless you know the key.

&#x09;	- The Key determines the output.

&#x09;		- The Encrypted data.

&#x09;		- The HASH.

&#x09;		- The Digital Signature.

&#x09;- Key Lengths:

&#x09;	- Any key can be found using brute-force attacks, unless you have the machine for the huge computation.

&#x09;	- Key length determine the computation needed to break the key.

&#x09;	- The larger the key length, the more harder it is to break the key.

&#x09;	- Symmetric Encryption.

&#x09;		- 128-bit or larger are common.

&#x09;		- In future, it becomes even larger.

&#x09;	- Asymmetric Encryption.

&#x09;		- Complex prime numbers.

&#x09;		- larger keys than symmetric keys.

&#x09;		- 3072 bits or larger.

&#x09;	- Key Stretching or Key Strengthening.

&#x09;		- A weak key is weak.

&#x09;		- Make a weak key stronger by performing multiple process.

&#x09;			- Hash a password, then hash that hash and again hash the resulting hash and so on....

&#x09;		- Brute forcing requires to decrypt the hash multiple times and using brute force to break the key rather than directly brute forcing the key.



Key Exchange:

\- A encryption key is important to decrypt the data, and it needs to be protected. How do we share the key safely across an insecure medium.

&#x09;- Out-of-Band Exchange:

&#x09;	- Exchanging the physically via telephone, courier or in-person, rather than using internet.

&#x09;- In-Band Exchange:

&#x09;	- Encrypting the key itself with additional encryption.

&#x09;	- Ex: Symmetric key can be encrypted using an Asymmetric key.

\- Real-time Key Exchange:

&#x09;- There is a need to exchange keys in no time without the compromising security.

&#x09;- Session Key:

&#x09;	- This is a temporary encryption method used by the client to encryption the data using the server's public key.

&#x09;	- It can be removed after a period of time and new session key is created for next session to ensure safety.

&#x09;	- The server decrypts the session key using its private key to encrypt the data.

\- Symmetric key for Asymmetric keys without exchange:

&#x09;- Key-Exchange Algorithms.

&#x09;- Screenshot 1.

&#x09;- This used public and private key of 2 individuals to create a symmetric key.

&#x09;- The resulting symmetric key is not actually exchanged between 2 individuals.

&#x09;- They used their own private key and take the other's public key and combine those together to get the symmetric key.

&#x09;- Ex: Diffie-Hellman Key Exchange.

&#x09;



Encryption Technologies:

\- TPM (Trusted Platform Module):

&#x09;- A specific hardware in a machine designed to perform cryptographic functions.

&#x09;- It itself is password protected.

&#x09;- It has:

&#x09;	- Cryptographic Processor:

&#x09;		- Performs random number generation.

&#x09;		- Key generation.

&#x09;	- Persistent Memory:

&#x09;		- A unique key that are specifically burned or stored in this memory during manufacturing.

&#x09;		- Cannot be changed or removed.

&#x09;		- Used to perform cryptographic functions.

&#x09;	- Versatile Memory:

&#x09;		- Hardware configs.

&#x09;		- Key Storage.

&#x09;		- Unique keys for BitLocker are stored here.

\- HSW (Hardware Security Module):

&#x09;- It is similar to TPM, but for datacenters.

&#x09;- TPM does cryptographic function for single system, but a datacenter has multiples systems, this HSW does cryptographic functions for the whole datacenter.

&#x09;- It is a cluster, so it need a power redundancy to ensure constant access.

&#x09;- Stores thousands of cryptographic keys.

&#x09;- It also has separate plug-in cards to help perform very fast cryptographic functions.

&#x09;- Key Backups.

&#x09;- Cryptographic Accelerators can be added to perform cryptographic function is real-time and fast.

\- Key Management System:

&#x09;- may be on-device or from cloud-based or may be from third-party.

&#x09;- Centralized Key-Manager:

&#x09;	- Stores all keys and manage keys from different services.

&#x09;	- Uses separate encryption for different data.

&#x09;	- Keys can be managed from one console.

&#x09;		- Create keys (SSL, TLS or SSH).

&#x09;		- Associate keys to specific users.

&#x09;		- Rotate Keys.

&#x09;		- Log key usage or important events.

\- Secure Enclave:

&#x09;- Our data is stored in different places since we use different systems in our daily life.

&#x09;- Secure Enclave is a processing hardware build in each mobile phone or laptop or anything we use daily.

&#x09;- Not a primary CPU, isolated from main processor.

&#x09;- Provides Extensive Security features:

&#x09;	- Has its own Boot ROM.

&#x09;	- Monitor system BOOT processes.

&#x09;	- True Random Number generator.

&#x09;	- Real-time Memory Encryption.

&#x09;	- ROOT cryptographic keys.

&#x09;	- Perform AES encryption in the H/W.



Obfuscation:

\- This is not an encryption, It is just a method to hide the data, making it difficult to see or understand.

\- Hide info in plain sight.

&#x09;- If you know the process used to hide the data, you can easily identify the data.

\- Most common method - Steganography.

\- Steganography:

&#x09;- Greek for "Concealed Writing".

&#x09;- Not an encryption, message is hidden, but its really there in plain sight.

&#x09;- Hence said - "Security through obscurity is not a security at all.

&#x09;- Cover-text or Cover-data:

&#x09;	- The data that is used to hide the actual data.

\- Common Steganography Tech:

&#x09;- Network:

&#x09;	- Embed messages into TCP packets.

&#x09;	- Message is divided and sent in specific bits via TCP packets.

&#x09;- Image:

&#x09;	- Embed message into image itself.

&#x09;	- Least Significant Bit.

&#x09;		- Method used to hide info in the LSB bit of a image.

&#x09;- Invisible watermarks:

&#x09;	- Dots in printers.

&#x09;		- A specific patter of dots in a printed paper, says the type of printer used to print that paper.

&#x09;- Audio:

&#x09;	- Embed data into audio, by modifying the audio file.

&#x09;	- A secret message in the audio itself.

&#x09;	- Similar to image steganography.

&#x09;- Video:

&#x09;	- Embed data as images in a video in between.

&#x09;	- A sequence of images.

&#x09;	- Potential to transfer info in large.

&#x09;	- Should manage the signal to noise ratio.

\- Tokenizer:

&#x09;- Replace a sensitive data with non-essential placeholder.

&#x09;- No encryption or hashing or any math involved. Mathematically do not match.

&#x09;- Common with credit-card processing.

&#x09;	- Using temp token during card validation.

&#x09;	- Attackers capturing the token cannot get the actual credit card info, and its temp. Discarded soon.

&#x09;	- Screenshot 1.

\- Data Masking:

&#x09;- Data Obfuscation:

&#x09;	- Hide a part of original data.

&#x09;- Screenshot 2.

&#x09;- Protect PII

&#x09;- Data is hidden from the plain sight only. Data is there always.

&#x09;- Controls the view based on permissions. Ex: Person viewing a ticket raised by a customer.

&#x09;- Many Different techniques:

&#x09;	- Shuffling.

&#x09;	- Substituting.

&#x09;	- Masking out.

&#x09;	- Encrypting.

&#x09;

&#x09;		

&#x09;

&#x09;	













&#x20;

