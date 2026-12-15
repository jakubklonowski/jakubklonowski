# Jakub Klonowski - Backend Developer (PHP & .NET)

I connect e-commerce platforms with legacy ERP systems (REST APIs in Symfony and ASP.NET Web API, two-way data sync, C# components for Visual FoxPro) and help with requirements, rollouts and client support.

**PHP:** PHP 7+, Symfony 7+ (Messenger, Doctrine ORM), PrestaShop, Composer, PSR<br>
**.NET:** C#, ASP.NET Web API, Dapper, ADO.NET, COM components for Visual FoxPro<br>
**Data:** MySQL/MariaDB, MS SQL<br>
**Quality & tooling:** PHPUnit, PHPStan, PHP-CS-Fixer, xUnit, CI (GitHub Actions), Git, SOLID, design patterns<br>
**AI:** Claude Code, context and permission configuration, test-verified AI output, currently learning spec-driven development<br>
**Infrastructure:** Docker, Debian, bash, nginx<br>
**Also:** Python, JavaScript

### Commercial experience
- **ERP integration:** built a REST API that connects a legacy ERP with PrestaShop stores. Two-way sync of 9 entity types (products, prices, stock, tax/currency/status dictionaries and product features mapped between multi-level, asymmetric data models) using the Inbox/Outbox pattern with idempotent message processing.
- **.NET:** built a module of a modular monolith in ASP.NET Web API (C#, Dapper). I write C# DLLs exposed as COM components so Visual FoxPro applications can call .NET code.
- **E-commerce:** maintain and extend over a dozen PrestaShop stores and their modules (orders, pricing and VAT, stock).
- **Implementations and client support:** I help gather and clarify requirements for new ERP installations and B2B and B2C platforms, mostly in calls and online meetings with clients. Afterwards I take part in the rollout and support the client.
- **Training and mentoring:** in-house trainings, documentation and intern mentoring at work. I also design and deliver trainings for people with disabilities.

### Featured project
**[Order Management API](https://github.com/jakubklonowski/order-management-api)** - Symfony 7.4 REST API for orders and inventory management.
- Pessimistic locking (`SELECT … FOR UPDATE`) for safe stock reservation under concurrency
- Transactional outbox via Symfony Messenger for emails and low-stock alerts
- JWT auth, OpenAPI docs, PHPStan level 8, CI, 210 tests against a real MySQL database

### Certificates
- Two certificates from [Bielik.ai](https://bielik.ai) local workshops (sponsored by Google)

### Contact
- 📧 jakubpklonowski@gmail.com
- 💼 [LinkedIn](https://www.linkedin.com/in/jakubklonowski/)
