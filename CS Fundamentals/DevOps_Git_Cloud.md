# DevOps, Git, Cloud & Architecture

See also: [CI/CD for data pipelines](../Data%20Engineering/Data%20Engineering%20-%20Intermediate%20&%20Advanced%20Concepts.md#14-testing-observability--cicd-for-data), [Design_Patterns.md](../OOP%20&%20Design/Design_Patterns.md).

---

## 1. Git

### Q: What is the difference between `git merge` and `git rebase`?

| `git merge` | `git rebase` |
|---|---|
| Joins two branches with a **merge commit** (unless it can fast-forward) | Replays your commits on top of another branch |
| Keeps the true history | Creates a straight, linear history |
| Existing commits are unchanged | Commits are **rewritten** with new hashes |
| Conflicts are resolved once | Conflicts may come up for each commit |

### Q: When do you use merge, and when rebase?
- **Merge**: to bring a finished feature into a shared branch (`main`), or when several people work on the branch.
- **Rebase**: to update your **own local** branch with the latest `main`, or to tidy commits before a pull request.
- **Golden rule**: never rebase commits that others have already pulled. If you must push a rebased branch of your own, use `git push --force-with-lease`.

---

## 2. Docker

### Q: What is Docker?
- A platform that packages, provisions and runs **containers**.
- A container packages an application with its libraries, configuration files and other dependencies. It shares the host's operating system kernel.
- Advantages:
  1. High portability: images can be registered and shared across hosts.
  2. Lower resource use than virtual machines.
  3. Faster deployment than virtual machines.

| Term | Meaning |
|---|---|
| **Image** | Read-only template containing everything needed to run the code |
| **Container** | A running instance of an image |
| **Dockerfile** | Instructions to build an image |
| **Registry** | Where images are stored (Docker Hub, ECR, ACR) |
| **Volume** | Storage that outlives the container |
| **Docker Compose** | Runs several containers together from one YAML file |

### Q: Container vs virtual machine
- A **VM** virtualises the hardware and runs a full guest operating system: gigabytes in size, starts in minutes, strong isolation.
- A **container** virtualises the operating system and shares the kernel: megabytes in size, starts in seconds, lighter isolation.

### Q: What was your contribution to the dockerisation of the app?
Replace this with your own facts. A structure to follow:
1. **Situation**: e.g. "works on my machine" problems, manual set-up of servers.
2. **What you did**: wrote the Dockerfile, moved configuration to environment variables, used Compose for local development, published images to a registry.
3. **Good practices**: small base image, multi-stage build, non-root user, `.dockerignore`, no secrets in the image.
4. **Result**: a number, such as set-up time before and after.

---

## 3. CI/CD

### Q: What is CI/CD?
- A DevOps and agile best practice that automates building, testing and releasing software.
- **Continuous Integration**: every change is merged often, then built and tested automatically.
- **Continuous Delivery**: every passing build is ready to release, with a manual approval.
- **Continuous Deployment**: every passing build goes to production automatically.
- **Jenkins** is a tool that automates this process. Others: GitHub Actions, GitLab CI, Azure DevOps.

### Q: What was your contribution to building CI/CD with Jenkins?
Replace this with your own facts. A structure to follow:
1. **Before**: how releases were done, and what went wrong.
2. **Your part**: e.g. wrote the `Jenkinsfile`, set up webhooks, added test and quality stages, stored credentials in Jenkins.
3. **Pipeline**: checkout → build → unit tests → code analysis → build image → deploy to test → approval → deploy to production.
4. **Result**: e.g. release time, failures caught earlier.

### Q: What is a YAML file? What are its uses?
- "YAML Ain't Markup Language": a human-readable format for configuration, based on indentation (spaces, never tabs).
- Used for Docker Compose, Kubernetes, GitHub Actions, Azure Pipelines, Ansible and OpenAPI files.
- Compared with JSON, it allows comments and is easier to read, but indentation errors are easy to make.
```yaml
services:
  web:
    image: my-app:1.0     # comments are allowed
    ports:
      - "8000:8000"
```

---

## 4. Architecture and APIs

### Q: What is microservices architecture?
- The application is split into small services, each built around **one business capability**, hosted and deployed separately, and ideally owning its own database.
- Clients usually reach them through an **API gateway**, which routes each request. Services talk over REST, gRPC or messaging (Kafka, RabbitMQ).

| | Monolith | Microservices |
|---|---|---|
| Deployment | All together | Each service on its own |
| Scaling | Whole application | Only the service that needs it |
| Failure | Can affect everything | Can be isolated |
| Complexity | Simple to start | Networking, monitoring, distributed data |

- A monolith is often the better start for a small team.

### Q: What is Swagger?
- A set of tools for designing, documenting and testing REST APIs, based on the **OpenAPI Specification** (formerly the Swagger Specification).
- **Swagger UI** shows an interactive page where you can try each endpoint. Client code can also be generated from the specification.
- FastAPI generates it automatically; in ASP.NET Core it is commonly added with Swashbuckle.

### Q: What is SSO?
- **Single Sign-On**: log in once with an **identity provider** (Microsoft Entra ID, Okta, Google) and use many applications without logging in again.
- Flow: the app redirects to the identity provider → the user logs in there → the app receives a signed token and trusts it.
- Protocols: **SAML** (enterprise, XML) and **OpenID Connect** (modern, built on OAuth 2.0). OAuth 2.0 alone is for authorisation, not login.
- Benefits: fewer passwords, central control, easy removal of access. Risk: a single point of failure, so protect it with MFA.

---

## 5. AWS

### Q: Which AWS products do you know or have used?
Mention only the ones you can discuss. The main ones:

| Area | Services |
|---|---|
| Compute | EC2 (servers), Lambda (serverless), ECS / EKS (containers) |
| Storage | S3 (objects), EBS (disks), EFS (shared files) |
| Databases | RDS / Aurora (relational), DynamoDB (NoSQL), ElastiCache |
| Data and analytics | Redshift (warehouse), Glue (ETL), Athena (SQL on S3), EMR (Spark), Kinesis (streaming) |
| Messaging | SQS (queue), SNS (publish/subscribe), EventBridge |
| Networking | VPC, Route 53 (DNS), CloudFront (CDN), API Gateway |
| Security and monitoring | IAM, KMS, Secrets Manager, CloudWatch, CloudTrail |

Azure equivalents: EC2 → Virtual Machines, Lambda → Functions, S3 → Blob Storage / ADLS, Redshift → Synapse / Fabric, Glue → Data Factory.
