# Security+ Notes

Nov 9, 2026 · @Pramith Kiran

# 1. Security Controls

## What they are

Security controls are safeguards, countermeasures, or policies that protect data, systems, and physical assets from threats and vulnerabilities. Their goal is to protect the **CIA triad**: Confidentiality, Integrity, and Availability.

Controls are described in two ways:

- **Category:** what the control is made of.
- **Type:** what the control does.

One control can have both. A firewall is a **technical** category control and a **preventive** type.

## Categories (what it's made of)

| Category | Meaning | Examples |
| --- | --- | --- |
| **Technical** | Implemented using systems | Firewall, antivirus, encryption |
| **Managerial** | Administrative: policies and procedures | Security policy, risk assessments |
| **Operational** | Carried out by people | Guard checking badges, security awareness training |
| **Physical** | Real-world objects that limit access | Locks, fences, badge readers |

## Types (what it does)

| Type | Purpose | Examples |
| --- | --- | --- |
| **Preventive** | Blocks access unless you're allowed | Firewall rules, guard checking badges |
| **Deterrent** | Discourages an attempt but doesn't block it | Splash screen warning, warning signs, front desk |
| **Detective** | Spots and logs an attempt, but doesn't necessarily stop it | System logs, weekly login report reviews, security patrols, motion detectors |
| **Corrective** | Reduces damage after an event so operations can continue | Backup recovery, incident response procedures, contacting police, fire extinguisher |
| **Compensating** | A temporary substitute when the main control isn't enough or can't be used yet | Temporary firewall rule until a patch is released, separation of duties, multiple guards, backup generator |
| **Directive** | A policy that tells people what they must do | Security policies, security training, "Authorized personnel only" sign, rules for storing sensitive files |

## Quick memory trick

Think of a break-in over time:

1. **Deterrent:** "Warning, this property is alarmed." This discourages attempts.
2. **Preventive:** The lock stops the intruder.
3. **Detective:** The alarm or camera notices the intruder.
4. **Corrective:** You repair the damage and restore from backup.

**Compensating** (a stand-in) and **Directive** (the rules) don't fit on this timeline.

# 2. CIA Triad

The CIA triad is the foundation of security. It's also called the **AIC triad**. Every security control exists to protect at least one of these three goals.

| Goal | Meaning |
| --- | --- |
| **Confidentiality** | Only authorized people can see the data |
| **Integrity** | Data isn't changed, accidentally or on purpose, between its origin and destination |
| **Availability** | Systems and data are up and accessible to authorized users when needed |

## Confidentiality

**Goal:** Prevent disclosure of information to unauthorized individuals.

- **Encryption:** Encodes data so only someone with the key can read it, for example before it is sent over a network.
- **Access control:** Limits who can see or use a resource, based on what they're authorized to do.
- **Authentication:** Proves who someone is before granting access.
  - **2FA:** Two factors, such as a password plus a code.
  - **MFA:** Two or more factors, such as a password, a phone, and a fingerprint.

## Integrity

**Goal:** Data stays unchanged from origin to destination, and any change is detectable.

- **Hashing:** Produces a fixed-length fingerprint of the data. If even one bit changes, the hash changes. Hashing *detects* tampering but doesn't prevent it.
- **Digital signature:** A hash of the data signed with the sender's private key. It proves the data came from that sender and wasn't altered.
- **Certificates:** Tie a public key to an identity, so you can trust that a digital signature really belongs to that person or site.
- **Non-repudiation:** The sender can't deny sending the data, and the data can't be denied to have been altered. Digital signatures provide it.

## Availability

**Goal:** Systems and networks stay up, and information is accessible to authorized users.

- **Redundancy:** Duplicate systems or components, so there is no single point of failure.
- **Fault tolerance:** The system keeps running when a component fails, for example RAID or failover servers.
- **Backups:** Let you recover data after loss or damage. They protect availability after a failure, but don't keep the system running during one.
- **Patching:** Keeping systems updated keeps them stable and closes vulnerabilities that could cause downtime.

# 3. Non-Repudiation

**Non-repudiation** means you can't deny what you said or sent. A signed contract is the everyday example. The signature shows who signed it, the signer can't deny it, and anyone else can verify it.

Non-repudiation combines two proofs:

- **Proof of integrity:** the data wasn't changed.
- **Proof of origin:** the data came from who it claims to.

## Proof of integrity

You can verify that received data is the same as the data that was sent by using a **hash**.

- A hash is a short string of text, also called a **message digest** or **fingerprint**.
- Change one character of the data and the hash is completely different.
- If the hash doesn't match, the data was changed and its integrity is compromised.
- A hash only tells you whether the **data** changed. It doesn't tell you who sent it.

To go beyond integrity, add proof of origin: authentication and non-repudiation.

## Proof of origin

Proof of origin verifies **who** sent the data.

- **Authentication:** confirms the source of the message.
- **Non-repudiation:** confirms the signature isn't fake, so the sender can't deny sending it. **Digital signatures** provide this.

## Signing digitally

**Rule:** sign with the **private key**, verify with the **public key**.

1. The sender hashes the message, then encrypts that hash with their private key. The result is the **digital signature**.
2. The sender sends the message plus the signature.
3. The receiver decrypts the signature with the sender's public key to get the hash.
4. The receiver hashes the received message and **compares** the two hashes.
5. If they match, the message is unchanged and it came from the sender. Any change to the message invalidates the signature.

**Creating a Digital Signature (Alice)**

Alice hashes the plaintext "You're hired, Bob" with a hashing algorithm. She encrypts that hash with her private key to create the digital signature. She then sends the plaintext and the signature together.

&#91;image: Creating a Digital Signature: Alice hashes the plaintext, encrypts the hash with her private key, and sends the plaintext with the signature\]

**Verifying a Digital Signature (Bob)**

Bob decrypts the signature with Alice's public key to recover the hash. He also hashes the plaintext he received. He then compares the two hashes.

&#91;image: Verifying a Digital Signature: Bob decrypts the signature with Alice's public key, hashes the plaintext, and compares the two hashes\]

# 4. AAA Framework

**AAA** stands for **Authentication, Authorization, and Accounting**. Before any of these happens, the user must first be **identified**.

| Step | Question it answers | What happens |
| --- | --- | --- |
| **Identification** | Who are you claiming to be? | You state your identity, such as a username |
| **Authentication** | Can you prove it? | You provide credentials, such as a password |
| **Authorization** | What are you allowed to do? | Access is granted based on who you are |
| **Accounting** | What did you do? | Activity is logged |

## Identification

You claim who you are, for example by entering a username.

## Authentication

You **prove** who you say you are. This is usually done with credentials such as a username and password. The credentials are sent on to the server that validates them.

## Authorization

Based on your identification and authentication, authorization decides **what access you have**.

## Accounting

Every security system should keep a log of what happened. Accounting records:

- Login time
- Data sent and received
- Logout time

## Authenticating people

**Authenticating a user through a firewall or VPN concentrator**

&#91;image: Authenticating a user: the client sends credentials to the firewall or VPN concentrator, which asks the AAA server to authenticate the user, and the approved credentials allow access to the internal file server\]

1. The client sends their credentials over the internet to the **firewall or VPN concentrator**.
2. The firewall passes them to the **AAA server** to be validated.
3. The AAA server runs authentication, authorization, and accounting, and returns its decision.
4. **Credentials valid:** the client gets access to the internal file server.
5. **Credentials invalid:** the request is denied.

## Authenticating systems

Administrators often manage many devices they can't see or sign in to directly. A device can't type a password on its own, so we don't store one on it.

Instead, we install a **digitally signed certificate** on the device. The device uses it to authenticate itself to internal systems. The certificate is issued by a **Certificate Authority (CA)**.

## Certificate Authority (CA)

Most organizations run their own CA.

1. The organization creates a certificate for a device and **signs it with its CA**.
2. The signed certificate is installed on the device and acts as an authentication factor.
3. The CA's own certificate is used to **validate** the device's certificate.

This is called **certificate-based authentication**.

**Device certificate signed by the CA, and the CA certificate signed by the root**

&#91;image: Certificate chain: the device certificate is signed by the CA, and the CA certificate is signed by the root\]

The device certificate is signed by the CA, and the CA certificate is signed by the root. The server uses this chain to check the device's certificate.

## Authorization models

Once a user is authenticated, we decide what they can access. Some people need access to the whole organization and others need limited access.

**The problem:** assigning permissions to each person one at a time.

**One user assigned each permission individually**

&#91;image: One user assigned three permissions individually: create a shipping label, track a shipment, view monthly shipment reports\]

**Many users, each assigned the same permissions individually**

&#91;image: Nine users, each assigned the same three permissions individually\]

Every user needs the same three permissions, so every permission is repeated for every person.

**The solution:** an **authorization model**, which is a named set of permissions assigned to a group of users who need the same access.

**Users assigned to the "Shipping and Receiving" model, which grants the three permissions**

&#91;image: Nine users assigned to the Shipping and Receiving authorization model, which grants the three permissions\]

For example, the **Shipping and Receiving** model grants three permissions: create shipping labels, track shipments, and view shipping reports. Every user in the group inherits all three.

### Why Authorization model helps

- Reduces complexity.
- Creates a simple relationship between users and resources.
- Makes access and permissions easy to understand.
- Works for any number of users or resources.

# 5. Gap Analysis

**In one line:** A gap analysis compares **where you are** (current security state) with **where you want to be** (the goal), and plans how to close the difference.

Organizations run gap analyses regularly to learn what security they need in the future and what must be updated. It takes research, resources, and many factors to build a plan from the current state to the goal.

## Step 1: Choose a framework (baseline)

A **baseline** is the set of goals you measure against. It shows where you are and where you should improve.

- Baselines can be **internal** goals or **standards** required for certain types of organizations.
- Examples of standards used as baselines:
  - **NIST SP 800-171 Rev. 2**, *Protecting Controlled Unclassified Information in Nonfederal Systems and Organizations*
  - **ISO/IEC 27001**, *Information security management systems*

**NIST SP 800-171 Rev. 2 and ISO/IEC 27001 as baseline examples**

&#91;image: Baseline examples: NIST Special Publication 800-171 Revision 2 and ISO/IEC 27001\]

## Step 2: Evaluate against the baseline

| Evaluate | Why | What to look at |
| --- | --- | --- |
| **People** | The right people are needed | Formal experience, current training, knowledge of security policies and procedures |
| **Process** | Even with the right people, the wrong processes leave gaps | Existing IT systems, existing central security policies and procedures |

## Step 3: Compare and contrast

- Start by comparing the **existing systems** to the baseline.
- Identify **weaknesses** in those systems.
- Find a way to overcome each weakness, including **compensating controls** and the most effective process to fix it.
- A detailed analysis does two things:
  - Examines the **broad security categories**.
  - Breaks each broad category into **smaller segments**.

**Detailed analysis example: NIST 3.1 Access Control requirements mapped to ISO 27001 controls (A.9.2.x)**

&#91;image: Detailed analysis example: NIST 3.1 Access Control basic security requirements mapped to AC-2 Account Management and ISO 27001 controls A.9.2.1 to A.9.2.6\]

The broad category **Access Control** is broken into specific requirements, such as limiting access to authorized users and limiting the transactions they can perform. Each requirement maps to matching controls in the other framework.

## Step 4: Analysis and report

After gathering data from processes, devices, and people, write a detailed document that summarizes what you found. It should compare:

- The detailed **baseline objectives**.
- A clear view of the **current state**.
- A detailed **goal state**.

It should also include a clear **path from the current state to the goal**. That path usually takes a lot of time, money, and changes to controls and to the organization itself.

### The final report contains

- A formal description of the **current security state**.
- A clear **pathway** to the goal.
- Extensive **details** on what is needed to reach the goal state.
- **Recommendations** to meet the baselines.

### Reading the report

**Gap analysis report: security requirements by location, color-coded**

&#91;image: Gap analysis report: security requirements by location 1 to 7, color-coded green, yellow, and red\]

| Color | Meaning |
| --- | --- |
| **Green** | Meeting the baseline |
| **Yellow** | Partway to the baseline |
| **Red** | Poor. Needs the most attention |

# 6. Zero Trust

**In one line:** Zero Trust means nothing is trusted by default, so every user, device, and process must prove itself every time it accesses a resource.

## The problem with traditional networks

In many older networks, once you get past the firewall the network is open. Users can hop from system to system with no further checks. Few controls exist inside, so unauthorized users and malicious software can move around just as freely as authorized users.

## The Zero Trust approach

- You authenticate **every time** you want access to any resource.
- This applies to every **device, user, and process** on the network.
- Many security administrators are moving to Zero Trust to keep unauthorized users out.
- Controls that help maintain a Zero Trust environment:
  - Multi-factor authentication (MFA)
  - Encryption
  - System controls
  - Additional firewalls, monitoring, and analysis

## Functional planes of operation

To implement Zero Trust, split the network into two functional planes. This applies to physical, virtual, and cloud components.

| Plane | Role | Examples |
| --- | --- | --- |
| **Data plane** | Does the actual work of moving data | A switch, router, or firewall processing frames, packets, and network data; processing and translating traffic so it moves from one part of the network to another |
| **Control plane** | Manages and configures what the data plane does | Setting policies, firewall rules, routing table entries, and how NAT (Network Address Translation) is handled, which decide how a packet is forwarded |

**A physical device showing the control plane and the data plane**

&#91;image: A physical network device with the control plane in the top section and the data plane in the bottom section with its ports\]

## Controlling trust

Zero Trust needs security controls, and also analysis of how those controls are working. These components do that:

### Adaptive identity

Examine the user's identity and apply security controls based on what the authentication process reveals. Risk factors to consider:

- The source, the requested resource, the location, the type of connection, and the IP address.
- The user's relationship to the organization.

Based on these, apply stronger controls and make authentication more secure when needed.

### Threat scope reduction

Limit the number of entry points to the network. Don't give access everywhere. Restrict access to internal networks or to VPN connections.

### Policy-driven access control

Take the information from adaptive identity and build policies from it. The policies examine all the data points and decide which type of authentication to use.

### Security zones

Broadly categorize users by where they are coming from and where they are going. Examples: trusted or untrusted, Marketing, IT, HR.

- Zones can **deny access directly**. Example: traffic from an untrusted zone trying to reach a trusted zone is denied automatically.
- Zones can also grant **implicit trust**. Example: someone in a trusted zone is allowed onto the internal network because of where they are.

**A subject's system in an untrusted zone, a gap, and the enterprise resource in the trusted zone**

&#91;image: Security zones: a subject and system in an untrusted zone, an empty box in the middle, and the enterprise resource in the trusted zone\]

Traffic moves from an untrusted zone to a trusted zone, and something must sit in the middle to enforce the policy. That is the policy enforcement point, shown next.

### Policy enforcement point (PEP)

The gatekeeper. It **allows, denies, monitors, or terminates** connections based on the network's rules and policies. It can be made up of several network components working together.

The PEP doesn't make the decision itself. It sends the traffic to the policy decision point.

**Subject → system (untrusted) → policy enforcement point → enterprise resource (trusted)**

&#91;image: Policy enforcement point sitting between the untrusted system and the trusted enterprise resource\]

### Policy decision point (PDP)

Makes the authentication decision. It has two components:

| Component | Job |
| --- | --- |
| **Policy engine** | Examines each access request against the preset policies and other information sources. It **grants, denies, or revokes** access. |
| **Policy administrator** | Takes the engine's decision and **forwards it to the PEP**. Any tokens or credentials created by the policy engine are sent to the PEP by the policy administrator. |

**The policy decision point made up of the policy engine and the policy administrator**

&#91;image: Policy decision point containing the policy engine and the policy administrator\]

## The whole architecture

**Zero Trust across the control plane and the data plane**

&#91;image: Zero Trust architecture: the policy decision point sits in the control plane, and the subject, system, policy enforcement point, and enterprise resource sit in the data plane\]

1. The subject uses a system to request a resource. The traffic is untrusted.
2. The **PEP** (data plane) intercepts it and sends the request to the **PDP**.
3. The **PDP** (control plane) decides. The policy engine makes the decision and the policy administrator passes it to the PEP.
4. The PEP then allows or denies the connection to the enterprise resource, which is trusted.

# 7. Physical Security

**In one line:** Physical security protects people, equipment, and facilities using physical things. These are **physical** controls in the control categories (section 1).

## Barricades and bollards

Barricades and bollards limit physical breaches. Bollards are short, sturdy posts that stop vehicles from driving into a building or area.

## Access control vestibule

A small room with **two doors** and a security guard. Also called a **mantrap**.

- Opening one door locks the other.
- Only **one person at a time** is allowed through.
- In some areas, the guard checks the person and issues a **temporary access card** that is needed to enter the next room.

&#91;image: An access control vestibule: a glass-walled room with two doors, with a person entering and another inside, and an emergency override button to exit\]

## Fences

- Must be **robust**.
- Must **prevent climbing**.

## Surveillance

- Security guards patrolling, often several.
- Multiple **CCTV** cameras, which may have **motion detection** and **object detection**.

## Guards and access badges

- The front desk has **two people**, which reduces the exposure to an attack.
- Guards **validate the ID** of each employee.
- **Badge readers log every entry** made with that ID.

## Lighting

- More light means more security, because it's easier to see in a well-lit area.
- Good lighting is important for **facial recognition** and cameras.

## Sensors

| Sensor | What it detects | Notes |
| --- | --- | --- |
| **Infrared** | Heat and movement | Used in motion detectors, in light and in dark |
| **Pressure** | Weight or pressure on a surface | Triggers when something steps on or presses it |
| **Microwave** | Movement | Covers a large area |
| **Ultrasonic** | Movement, using sound waves | Also used for collision detection |

# 8. Deception and Disruption

**In one line:** Deception technologies are fake systems and data planted to attract attackers. Any interaction with them is suspicious, so they give an early warning and show what attackers do.

| Tool | What it is |
| --- | --- |
| **Honeypot** | A single fake system |
| **Honeynet** | A network of multiple honeypots |
| **Honeyfile** | A fake bait file |
| **Honeytoken** | Fake credentials or data that can be traced |

## Honeypot

A fake system set up on the network to look like a real one and attract attackers.

- It runs in a **virtual** environment.
- It is useful reconnaissance: you can learn what attackers do after they gain access.

## Honeynet

A network of multiple honeypots, set up to look like a real network.

It may include servers, workstations, routers, switches, firewalls, and more.

## Honeyfile

A bait file, such as **password.txt**, that contains fake credentials.

When someone opens the file, it **sends an alert**. This shows that the system has been compromised.

## Honeytoken

Similar to a honeyfile, but the bait is fake **data** instead of a file: API credentials, browser cookies, or other tokens that can be traced.

When the token is used, an **alert** is raised. This shows that the data was stolen and can help identify who is using it.

# 9. Change Management

**In one line:** Change management is a formal process for approving, testing, scheduling, and rolling out changes so they don't cause downtime, confusion, or mistakes.

## Why it matters

In a large organization, one change to a router, firewall, or application can affect many networks and computers. If anyone could change things whenever they wanted, without telling anyone, applications would break and systems would become inconsistent.

Changes should still happen often. Less frequent updates means less security, which is why companies like Microsoft update their systems constantly. The goal is to make changes **safely**, not to avoid them.

## Change control policy

A formal **change control process** covers updates such as software upgrades, patches, and firewall or router changes. A clear policy should define:

- How often changes or updates happen.
- How long each update takes.
- The installation procedure.
- Backups.
- Rollback procedures.

Almost every company has its own process. Without one, even making a simple change becomes very hard.

## The change control process

### 1. Approval process

1. Fill out and document a **change request form**, with all the details the change control board needs.
2. State the **purpose** of the change.
3. Identify the **scope**: what the change affects.
4. Schedule the **date, time, and duration**.
5. Analyze the **risk and impact**.
6. Get **approval from the change control board** with all of this information.
7. After the change, collect **end-user feedback and acceptance**.

### 2. Ownership

The **owner** is the person or group in the organization who wants the change.

- Owners don't make the change themselves. They **manage the process**.
- They are kept informed of progress.
- They make sure the system is tested for problems before the change goes live.

### 3. Stakeholders

**Stakeholders** are the people or departments affected by the change.

The IT team should identify **every stakeholder** and include them **before** planning the change.

### 4. Impact analysis

Rate the risk as **high, medium, or low**. Look at risk from both sides:

| Risk of NOT making the change | Risk of making the change |
| --- | --- |
| A security vulnerability stays open | The fix doesn't solve the real problem |
| The application becomes unavailable | The fix breaks another component |
| Unexpected downtime for other stakeholders, or for secondary services that depend on the primary application | The fix has bugs, or causes operating system failures |
|  | The fix corrupts data, so backups are needed |

### 5. Testing

Test every component that will change **before** it goes into **production**.

Use a **sandbox testing environment**: a safe copy of the production environment. In the sandbox you should:

- Make the change, apply the upgrade or patch, and see if anything breaks.
- Test the backups and the backup plans.
- **Document everything.**

### 6. Backout plan

A plan to return to the previous working state if the change fails. Prepare it before the change begins.

### 7. Maintenance window

Choose a time to make the change. This is often the hardest part, because downtime can affect a large part of production.

**Overnight or early-morning updates** are usually best.

## Standard operating procedures (SOPs)

The change control process is critical to the organization, so:

- Document it so well that any part of the company can read and understand it.
- Include it in the **standard operating procedures**.
- Don't allow changes to the process itself without approval.
- Keep improving it so it stays efficient.

# 10. Technical Change Management

**In one line:** This is change management from the technical team's side: how the approved plan is actually carried out without breaking anything.

## Allow lists and deny lists

Any application can be dangerous, since it may contain malware or vulnerabilities. A technical person may be assigned to build an **allow list** or **deny list**, and security policies use these lists to control which applications can run.

| List | Rule |
| --- | --- |
| **Allow list** | Nothing runs unless it is approved |
| **Deny list** | Nothing on the list is allowed to run. Everything else is allowed |

## Restricted activities (scope)

- The **scope** of a change defines which components are covered. Define it before making any change.
- A change approval is not general permission. It is **specific** to the approved components.
- Changing anything outside the approved list isn't allowed.
- Sometimes the scope **must be expanded**. For example, an update may require a config change that wasn't approved. In that case, expand the scope, but only when needed.
- You can't predict every outcome. A well-documented change control process, with every step written down, covers this.

## Downtime

Changes made while systems are in use can make services unavailable and disrupt the change. So changes are made during **non-production hours**.

To avoid downtime, use the secondary system:

1. Switch traffic to the **secondary** system.
2. **Update the primary** and test it.
3. Switch back to the updated primary and watch for crashes.
4. If the primary works fine, **update the secondary** too.

If the updated primary has problems, switch back to the clean, un-updated secondary, fix the primary, and switch again.

- **Automate** the switching process.
- Always have a **backout plan**.
- If downtime is scheduled, notify everyone by **email or calendar updates**.

## Restart

Reboot the system before bringing it back online.

- The change or update itself may require a reboot.
- A reboot also checks for crashes.
- It proves the change is **stable** after a power cycle or power outage.
- Some changes only need small services restarted, which is fast. Others need the whole system restarted.
- In some cases the whole application must shut down. Notify users first so they can save their work and log out completely. Then restart and relaunch.

## Legacy systems

A **legacy system** is an application that has run unchanged for years. Often there is no vendor support.

When updating one:

- Keep a **backup**.
- Document every change. This helps you understand the system and gives future staff a record.
- Don't be intimidated. It may be less complex than you think. Become the expert.
- It may have its own complex policies and procedures that must be followed.

## Dependencies

Systems often depend on other systems. To update system A, you may need to update system B first.

- Dependencies can be **services** or **libraries**.
- Changing one component can require changes or reboots in many others.
- They may not be on the same system. For example, updating firewall software may require updating the firewall on multiple systems.

## Documentation

Documentation goes out of date quickly, so the documentation needs its own change management process. It includes:

- Diagrams.
- IP addresses and network configurations.
- New policies and procedures for new systems.

## Version control

Track and record all changes and configurations over time, with backups.

- Helps with **rollback**.
- Tracks many versions of configs and OS patches.
- Can use built-in or third-party version control tools.

# 11. Public Key Infrastructure (PKI)

**In one line:** PKI is the system of policies, procedures, hardware, software, and people used to **create, distribute, manage, store, and revoke digital certificates**.

- It takes a lot of planning to decide which encryption methods a company will use.
- It's a **layer of trust** for the company. A certificate, together with a **certificate authority (CA)**, proves that a person or device is who they say they are.

## Symmetric vs. asymmetric encryption

|  | **Symmetric** | **Asymmetric** |
| --- | --- | --- |
| **Keys** | One key, used to encrypt and decrypt | Two keys: a public key and a private key |
| **Also called** | Secret key or shared key algorithm | Public key cryptography |
| **Speed** | Very fast and simpler | Slower |
| **Main problem** | Doesn't scale: every pair of people needs its own shared key, so the number of keys grows quickly | Needs more math and processing |

In practice, the two are often **combined**. Asymmetric encryption protects the exchange of a symmetric key, and symmetric encryption then handles the bulk of the data quickly.

## Asymmetric encryption

- Encrypt with one key, decrypt with the other.
- The two keys are **mathematically related** and are created together.
- The **public key** is shared with everyone. The **private key** belongs to one person only.
- Only the private key can decrypt data encrypted with its matching public key.
- You **can't reverse-engineer**** the private key** from the public key.

### Key-pair generation

**Alice's key generation**

&#91;image: Alice's key generation: a large random number goes into a key generation program, which produces Alice's public key and Alice's private key\]

1. A **large random number** goes into a key generation program.
2. The program produces two keys: **Alice's public key** and **Alice's private key**.

It relies on randomization, large prime numbers, and a lot of math. Everyone can hold the public key. Only its owner holds the private key.

### How it works: Bob sends a secret to Alice

**Bob encrypts with Alice's public key, Alice decrypts with her private key**

&#91;image: Bob encrypts the plaintext Hello, Alice with Alice's public key to produce ciphertext, and Alice decrypts the ciphertext with her private key to recover the plaintext\]

1. Bob wants to send confidential data to Alice. He doesn't send the plaintext.
2. Bob **encrypts the plaintext with Alice's public key**, which produces **ciphertext**.
3. Bob sends the ciphertext to Alice.
4. Only **Alice's private key** can decrypt it. Alice decrypts it and gets the plaintext.

## Key escrow

An organization handles a huge number of keys. To manage them, it can:

- Give its private keys to a **third party** to handle, or
- Set up its own **key escrow**: a secure vault that stores and manages the private keys.

**Why it's needed:**

- When an employee leaves, data they encrypted can still be decrypted with their private key, which is stored in the escrow.
- In **business arrangements**, the organization may need to handle a partner's data, and the key can be kept in escrow and used when needed.

**Is it controversial?** Yes, because someone else holds the keys. But it is needed and can't be avoided, so it must be protected carefully.

# 12. Encrypting Data

**In one line:** Data can be encrypted where it is stored (at rest), where it is stored in a database, and while it moves across a network (in transit).

## Encrypting stored data (data at rest)

| Type | What it encrypts | Examples |
| --- | --- | --- |
| **Full disk (volume) encryption** | Everything on the disk, such as SSDs and hard drives | **BitLocker** (Windows), **FileVault** (macOS) |
| **File encryption** | A specific file, or the files in a specific folder | **EFS**, the Encrypting File System (Windows). Other operating systems often use third-party tools |

## Database encryption

Companies store their data in databases, and the database needs to be protected with encryption.

**An unencrypted employee table with ID, name, and SSN columns**

&#91;image: An unencrypted employee table with Employee ID, First Name, Last Name, and SSN columns\]

### Transparent encryption

- Encrypts the **entire database** with a symmetric key.
- Each time data is accessed, it must be decrypted and then searched.

**The same table with every column encrypted**

&#91;image: The same employee table with every column encrypted, shown as hexadecimal values\]

### Record-level encryption

- Encrypts **individual columns**, each with its own symmetric key.
- Useful when you need specific data. You can search by the unencrypted ID and retrieve just the data you need.

**Only the SSN column is encrypted, and the rest stays readable**

&#91;image: The employee table with only the SSN column encrypted, while Employee ID and names stay readable\]

## Transport encryption (data in transit)

Protects data as it travels across the network.

**A VPN tunnel between a corporate network and a remote site, with a firewall or VPN concentrator at each end**

&#91;image: A VPN tunnel between a corporate network and a remote site, with a firewall or VPN concentrator at each end\]

| Method | How it works |
| --- | --- |
| **Application encryption** | The application encrypts its own traffic. Example: browsers use **HTTPS** |
| **VPN** | Encrypts **all** traffic, no matter which application is used |

VPN types:

- **Client-based VPN** uses **SSL/TLS**.
- **Site-to-site VPN** uses **IPsec**.

## Encryption algorithms

Before two applications can communicate securely, they must agree on a common, suitable **encryption algorithm**.

- You can't encrypt with one algorithm and decrypt with another. Both sides must use the same one.
- This negotiation is hidden from the end user.
- Each algorithm has its own advantages and disadvantages.

**Example: DES and AES**

**DES and AES encryption algorithms side by side**

&#91;image: DES encryption steps: 64-bit plaintext, initial permutation, 16 rounds on each half, final permutation, 64-bit ciphertext. AES: plaintext and a secret key of 128, 192, or 256 bits go through the cipher to produce ciphertext\]

|  | **DES** | **AES** |
| --- | --- | --- |
| **Complexity** | Simpler | More complex |
| **Block size** | 64-bit plaintext, 64-bit ciphertext | Plaintext and ciphertext of 128, 192, or 256 bits |
| **Process** | Initial permutation, 16 rounds on each half, final permutation | The plaintext and a secret key go through the cipher |
| **Key length** | Fixed | **128, 192, or 256 bits** |

## Cryptographic keys

- Encryption algorithms are **public**. Anyone can study the exact math.
- What you can't see is the **key**. Without it, you can't decrypt the data or reverse-engineer how it was encrypted.
- The **key determines the output**: the encrypted data, the hash, and the digital signature.

## Key length

Any key can be broken by **brute force** if you have a machine powerful enough for the computation. **Key length** determines how much computation that takes. The longer the key, the harder it is to break.

| Encryption | Typical key length |
| --- | --- |
| **Symmetric** | 128 bits or larger, and getting larger over time |
| **Asymmetric** | 3072 bits or larger. It uses complex prime numbers, so the keys are longer than symmetric keys |

### Key stretching (key strengthening)

A weak key is weak. **Key stretching** makes it stronger by running it through many rounds of processing.

- Example: hash a password, then hash the resulting hash, then hash that hash again, and so on.
- To brute force it, an attacker has to repeat that whole process for every guess, instead of just trying keys directly. This makes each guess much slower.

# 13. Key Exchange

**In one line:** An encryption key must be protected, so the challenge is sharing it safely over an insecure network.

## Sharing a key safely

| Method | How it works | Example |
| --- | --- | --- |
| **Out-of-band exchange** | Send the key by a different channel than the internet, so it can't be intercepted there | Telephone, courier, or in person |
| **In-band exchange** | Send the key over the network, but **encrypt the key itself** with additional encryption | Encrypt a symmetric key with an asymmetric key |

## Real-time key exchange

Often keys need to be exchanged instantly, without compromising security. Out-of-band isn't practical for that, so the exchange has to happen in-band.

### Session keys

A **session key** is a temporary symmetric key used for one communication session.

1. The client creates the session key.
2. The client **encrypts it with the server's public key** and sends it.
3. The server **decrypts it with its private key**.
4. Both sides now use the session key to encrypt the data. Symmetric encryption is fast, so it handles the data.
5. When the session ends, the key is discarded. The next session gets a **new** session key, which limits the damage if one key is ever compromised.

## Creating a symmetric key without sending it

**Key-exchange algorithms** let two people create the **same symmetric key** without ever sending it.

**Bob and Alice each combine their own private key with the other's public key to get the same symmetric key**

&#91;image: Key exchange: Bob combines his private key with Alice's public key, and Alice combines her private key with Bob's public key, and each gets the same symmetric key\]

- Each person uses their **own private key** together with the **other person's public key**.
- Combining them produces the same **symmetric key** on both sides.
- The symmetric key itself is **never transmitted** between them.
- Example: **Diffie-Hellman key exchange**.

# 14. Encryption Technologies

**In one line:** These are the hardware and software tools that generate, store, and manage encryption keys.

| Technology | What it is | Scale |
| --- | --- | --- |
| **TPM** | A hardware chip that does cryptographic functions | One device |
| **HSM** | High-end hardware for cryptographic functions and key storage | A whole data center |
| **Key management system** | Central software for creating and managing keys | An organization |
| **Secure enclave** | An isolated processor inside a device | One device |

## TPM (Trusted Platform Module)

A hardware chip built into a machine to perform cryptographic functions. The TPM is itself **password protected**.

It contains:

- **Cryptographic processor:** does random number generation and key generation.
- **Persistent memory:** holds a **unique key** burned in during manufacturing. It **can't be changed or removed**, and it is used to perform cryptographic functions.
- **Versatile memory:** holds hardware configuration, key storage, and the unique keys used by **BitLocker**.

## HSM (Hardware Security Module)

Similar to a TPM, but built for **data centers**.

- A TPM does cryptographic functions for **one system**. An HSM does them for the **whole data center**.
- It is usually a **cluster**, so it needs **redundant power** to keep access constant.
- It stores **thousands of cryptographic keys**.
- It supports **key backups**.
- It can have separate **plug-in cards (cryptographic accelerators)** for very fast, real-time cryptographic operations.

## Key management system

Keys can be managed on the device, in the cloud, or by a third party.

A **centralized key manager** stores and manages the keys for many different services. It uses separate encryption for different data. From one console you can:

- **Create keys** (SSL, TLS, or SSH).
- **Associate keys with specific users.**
- **Rotate keys.**
- **Log key usage** and important events.

## Secure enclave

Our data lives in many places, since we use many different devices every day. A **secure enclave** is processing hardware built into phones, laptops, and other everyday devices.

- It is **not the main CPU**. It is **isolated** from the main processor.
- It has extensive security features:
  - Its own **boot ROM**.
  - **Monitors the system boot process.**
  - A **true random number generator.**
  - **Real-time memory encryption.**
  - **Root cryptographic keys.**
  - **AES encryption done in hardware.**
