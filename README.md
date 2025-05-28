# 🚀 XPHub Adapter Service

The XPHub Adapter Service is a lightweight, scalable integration service that serves as a central gateway for connecting internal microservices to external business partners. Built on top of Apache Camel, it enables seamless API mediation, protocol bridging, message transformation, and more. 

# 📌 Overview
The XPHub Adapter Service provides:

🔗 Protocol Bridging (REST ↔️ SOAP / JSON ↔️ XML / etc.)
🔄 Message Mediation & Transformation
🧩 Enterprise Integration Patterns (EIPs)
🛡️ Centralized Authentication and Authorization
🌐 RESTful API Gateway
🚀 Fast startup with low memory footprint via Quarkus native image.
It is designed to be extensible and modular, allowing new integrations to be added quickly using Camel’s rich set of components and patterns.

# 🧱 Architecture Summary

External Partner] 
      ↓ (HTTPS / REST)
[XPHub Adapter Service]
      ↓ (Internal Routing / EIPs)
[Internal Microservices / APIs / Databases / Systems]

# 🛠️ Technologies Used

- Apache Camel
- Kaoto 

# 🧪 Local Development

*Prerequisites* 

- Java 21
- Maven 3.8+
- Docker

# 📞 Contact

For questions or support, contact:

- 👤 Yauri Attamimi
- 📧 yauri@xperiencehr.com
- 🏢 xperiencehr.com
