# Serve App Architecture

The proposed architecture introduces two distinct mobile applications catering to different personas within the SERVE ecosystem.

* **Serve App:** A volunteer-centric experience focused on discovering opportunities, contributing, managing volunteering commitments and growing as a Servean.
* **Serve Hub App:** An organisation-centric experience focused on enabling admins and coordinators to manage volunteering initiatives, needs, volunteers and service delivery.

<figure><img src="../../.gitbook/assets/SERVE App Architecture Overview (1).png" alt=""><figcaption></figcaption></figure>

Both applications will be built on a common mobile foundation, sharing API clients, authentication libraries, reusable components and a consistent design system.

Keycloak will provide a common identity and authentication mechanism, enabling individuals to use the same Servean account across both applications.

The applications will leverage existing SERVE platform capabilities, including Need, Volunteering, Fulfill, Serve Hub Service, Serve RC and Agentic AI, without duplicating backend business logic.

#### Architectural Principles

* Persona-centric user experiences.
* API-first architecture.
* Common identity across applications.
* Reusable mobile components and libraries.
* Single source of truth for data.
* Independent application release cycles.
* Seamless integration with Serve Vishwas and Agentic AI.
