# Cardea Users Group Meeting

**Agenda:**

1. Welcome to Cardea Users Group!
2. Linux Foundation Anti-Trust Policy
3. Linux Foundation Code of Conduct
4. Current Project Overview
5. Demo
6. Users Group Organization
7. Cardea Project Goals
8. Other business

Items for next weeks agenda:


**Meeting Notes:**
Cardea Users Group Meeting Notes
2021 05 13

Agenda:
1. Welcome to Cardea Users Group!
 a. Review that meeting will be recorded and available after for anyone who wants to review and/or could not attend
 b. Repositories are currently hosted by Indicio but will be converted to LFPH

2. Linux Foundation Anti-Trust Policy
 a. https://www.linuxfoundation.org/antitrust-policy/

3. Linux Foundation Code of Conduct
 a. Avoid discussions of prices, procurement of goods/services
 b. We are using an adapted code of conduct to fit a working group-based, rather than event-based, meeting structure
 c. Issues can be reported to Ken Ebert, Keela Shatzkin or the Linux Foundation if it relates to either of the chairs

4. Current Project Overview by Heather Dahl, Adrien Sanglier
 a. How can we help the air travel community to recover?
  i. How can we share data across the ecosystem?
  ii. Verifiable credentials facilitate data sharing, security, and privacy
 b. The SITA Aruba project demonstrates that everyone can be at the same table to share this data and interact
  i. Share a health status credential with a government
  ii. Receive a “trusted traveler” credential
 c. Animation that explains the project
  i. https://www.sita.aero/resources/videos/happy-traveler-card/
 d. Benefits:
  i. Verifiers won’t see or store personal information
  ii. Governments won’t have to manage large central databases of health information
  iii. Travelers can control their data and protect their privacy
 e. Questions for Adrien:
  i. How can TOIP help/participate?
   1. There is potential in this relationship, let’s look at how to align and formalize
  ii. Who did the development?
   1. A joint venture between Indicio (development), SITA (industry knowledge, relationships, advice), and the government of Aruba
   2. An additional objective was to ensure loose coupling so adoption was easier for all parties
  iii. Was the IATA framework incorporated in any way?
   1. IATA is more focused on border crossing, this initiative is focused on a reusable credential that can be used in places in addition to travel
 f. A big goal was to establish a working example (POC) that shows it works in the real world
  i. Working software, engaged partners
  ii. Not just theoretical or “slide-ware”
  iii. Focus on interoperability

5. Demo
 a. Discussion of components
  i. All rely on work underlying work done by Aries, Indy, Ursa and add specific UI/UX to implement specific workflows 
  ii. List:
   1. Holder (AriesBifold)
   2. Mediator (ACA-Py)
   3. Lab enterprise agent (ACA-Py)
   4. Government enterprise agent (ACA-Py)
   5. Verifier agents (Aries Bifold)
 b. Separation of lab and government, health and Trusted Traveler credentials allows the system to work off of the latest scientific information
  i. Can govern how much information is shared/available to each party for their verification needs (i.e. happy pass- no personal information or Person details to verify who the credentials belong to)
 c. Questions about the ecosystem/agents:
  i. I have never heard of a mediator, is it similar to a cloud agent?
   1. It is most like a router that helps agents that aren’t permanently connected to the network. It uses DIDCOMM to secure messages/routing

6. Users Group Organization
 a. 2 co-chairs:
  i. Ken Ebert
   1. CTO at Indicio
   2. Previously at the Sovrin Foundation
   3. Worked in identity in the medical space
  ii. Keela Shatzkin
   1. Health and medical exchange for over 10 years
   2. Solving problems for security, privacy (such as HIPAA), interoperability (in fragmented US health care system)
 b. Will alternate hosting meetings
 c. Membership is open to all
  i. Feel free to comment, participate as we try to coordinate around the globe
 d. There is also a steering committee that meets monthly
 e. Questions:
  i. Down the road, will there be a desire to incorporate contact tracing?
   1. There are mechanisms that are privacy destroying and others that are privacy preserving (such as identity escrow)
   2. There is also important discussion around contact tracing governance

7. Cardea Project Goals
 a. Make the project interoperable
  i. How do we achieve interoperability beyond Aries?
  ii. Is there data interoperability or is there complete interoperability?
   1. The W3C verifiable credentials model doesn’t specify the format; it provides examples, but doesn’t dictate. Supporting JSON-LD would improve interoperability.
   2. International standards are shifting towards FHIR (in either XML or JSON). A plugin or translator will be important
   3. Standardizing schemas
  iii. Scopes of Interoperability:
   1. Source data
   2. Schemas
   3. Credentials
   4. Signature Schemes
  iv. Good Health Pass Initiative, CCI (COVID Credentials Initiative) are also working in this space
 b. Easily deployable reference agent
  i. Shorten the experience of getting up and running
   1. Medcreds discussing this problem immediately following this meeting; collaboration is welcome
 c. Interoperability testing
  i. Specify interop profiles
   1. Labtest, vaccine, etc.
  ii. Refer to other organization’s standards rather than create another standards body
 d. Interoperability at governance layers
  i. Work with standards organizations and conform where possible, create and propose standards where they don’t yet exist
 
8. Other business

Items for next weeks agenda:
 Next meeting:
  Same time and location next week Moving to a registration system eventually
  Info is currently available on the slack channel

Future Agendas:
 1. Could this solution be used for contact tracing?
 2. Investigate CCI and Good Health Pass Initiative?