# Solution Architecture - Vishwas Enhancements

<figure><img src="../../.gitbook/assets/Serve Solution Architecture Overview.png" alt=""><figcaption></figcaption></figure>

The Serve Solution Architecture has been enhanced to incorporate Vishwas, the trust layer of the Volunteering DPI. These enhancements enable trusted identity verification, consent-based information sharing, claim attestation and the issuance of portable, verifiable credentials across the volunteering ecosystem.

The existing microservice architecture is retained, with additional capabilities introduced within the respective building blocks and clearer separation of their responsibilities.

The architecture also supports modular adoption of SERVE as a Digital Public Good (DPG), enabling organisations to adopt relevant capabilities while integrating with their existing applications, identity systems and data.

#### **1. Serve - Reference Solution**

**Volunteer Credential Wallet**

A digital wallet that enables volunteers to hold, view, manage and share their verifiable credentials. A volunteer can build a collection of credentials throughout their volunteering journey, including:

* Identity verification
* Skills and competencies
* Volunteering hours and contributions
* Training and certifications
* Volunteering experience

Volunteers can selectively present relevant credentials to other organisations, enabling portability of trust across volunteering networks.

#### **2. Serve RC - Registry and Credential Infrastructure**

Serve RC is extended to support the foundational data and credential infrastructure required for Vishwas.

| Building block               | Description                                                                                        |
| ---------------------------- | -------------------------------------------------------------------------------------------------- |
| Consent Records              | Maintains records of consent granted, modified or withdrawn by individuals and organisations.      |
| Claims & Attestations        | Stores claims made by volunteers and corresponding attestations, evidence and assessment outcomes. |
| Volunteer Credentials        | Maintains issued credential records and associated metadata.                                       |
| Credential Schemas           | Defines standardised structures for different types of volunteering credentials.                   |
| Signing, Revocation & Status | Supports cryptographic signing, credential authenticity, validity and revocation management.       |

The credential infrastructure is proposed to leverage Sunbird RC, subject to validation of its supported capabilities and standards.

#### **3. Serve Volunteering (Existing Microservice) - Trust Management**

Serve Volunteering manages the business workflows associated with establishing and maintaining trust.

| **Component**        | **Description**                                                                                                                        |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Consent Management   | Manages consent requests, permissions, withdrawal and information-sharing policies.                                                    |
| Claims & Attestation | Enables volunteers to make claims about their identity, skills and experience, and authorised organisations to assess and attest them. |
| Credentialing        | Manages credential eligibility, issuance triggers, issuer authorisation and credential lifecycle.                                      |

Credentialing is designed as a **generic, schema-driven capability**, allowing new credential types to be introduced without significant changes to the underlying application.

### 4. Pluggable Identity Module

Identity is designed as a foundational, replaceable capability rather than being tightly coupled with the volunteering business workflows.

SERVE provides a reference Identity implementation supporting:

* Common User registration and management across all personas
* Authentication through Keycloak
* Email and mobile verification through the Verification capability
* Identity mapping between authenticated identities and canonical User records
* Integration with the User Registry

The reference Identity module is initially proposed to be packaged within Serve Volunteering, with clear separation from volunteer-specific business logic.

The module is designed to be reusable within other SERVE deployment configurations and replaceable with an organisation's existing Identity and User management systems.

Identity remains independent of Agency memberships and roles, allowing an individual to participate in multiple capacities across different organisations using a common identity.

Volunteer-specific profile information and volunteering business workflows remain within the Volunteering domain.

### 5. Serve Hub - Organisation, Verification and Integration

Serve Hub provides the common organisational and verification foundation for the SERVE ecosystem.

Its primary capabilities include:

* Agency and Organisation onboarding
* Agency review, attestation and activation
* Agency lifecycle management
* Memberships and role management
* Identity, Agency and other verification capabilities
* Credential verification
* External system integration
* Future network interoperability

Serve Hub enables organisations to establish their identity and participation within the volunteering ecosystem, while providing reusable verification capabilities that can be consumed by other SERVE components.

Verification is designed as a generic capability, enabling integration with different verification providers without tightly coupling verification mechanisms with individual business workflows.

As the Volunteering DPI evolves, Serve Hub will also support interoperability with external volunteering platforms and networks.

Serve Hub is not designed as a central gateway through which all SERVE transactions must pass. The respective microservices continue to own and expose their business capabilities.

#### **6. Serve Fulfil and Serve Need**

The existing business responsibilities of Serve Fulfil and Serve Need are retained.

Serve Fulfil acts as a source of contribution data, such as completed volunteering engagements, sessions delivered and volunteering hours, which can subsequently be used for claims, attestation and credential issuance.

Serve Need can consume verified claims and credentials to support eligibility checks and need-specific volunteer requirements.

Both microservices leverage the common organisational foundation provided by Serve Hub and the configured Identity implementation, while retaining ownership of their respective business workflows.

### **Credential Trust Model**

The architecture adopts the Issuer–Holder–Verifier model, enabling trust to extend beyond a single platform or organisation.

<figure><img src="../../.gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>

### Modular Adoption

SERVE is designed to enable organisations to adopt relevant business capabilities without necessarily replacing their existing technology ecosystem.

An organisation may adopt Serve Volunteering for volunteer management, consent, claims and credentials, along with the common organisational capabilities provided by Serve Hub, without adopting Serve Need or Serve Fulfil.

Similarly, organisations may adopt the relevant Need management capabilities or the complete SERVE reference solution.

The pluggable Identity architecture enables organisations to use the SERVE reference Identity implementation or integrate with their existing Identity and User management systems.

### Architectural Outcome

With these enhancements, SERVE evolves from a volunteering management platform into an infrastructure that enables portable, verifiable and interoperable trust.

Volunteers can carry their verified identity, skills, experience and contributions across organisations, while organisations can establish trust without necessarily repeating the entire verification and assessment process.

The architecture maintains a clear separation between volunteering business workflows, organisational management, identity, registry and credential infrastructure, external verification and volunteer-facing experiences.

By supporting modular adoption and integration with existing organisational systems, SERVE strengthens its value as a Digital Public Good while enabling the larger vision of the Volunteering DPI.
