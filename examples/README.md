# Worked Example

A complete example of what the skill produces for one posting. The company, the
posting, and the candidate are fictional, so anyone can see the full method without
real data being shared.

## The posting (short version)

**Northwind Cloud, Backend Engineer, Remote US**
Build and own Java and Spring Boot microservices behind our billing platform.
Required: Java, Spring Boot, REST APIs, PostgreSQL, AWS, Docker, CI/CD.
Preferred: Kafka, Kubernetes, GraphQL, Redis.
Two to four years of experience.

## The candidate (base resume facts)

Backend developer, 3 years. Java, Spring Boot, Python, REST APIs, PostgreSQL,
MongoDB, AWS, Docker, Jenkins CI/CD, Redis. Built payment-adjacent reporting services
and a GraphQL API at a previous role. No Kafka, no Kubernetes.

## Fit score: 84 percent (estimate)

- Required skills: 7 of 8 covered (Kafka missing)
- Preferred skills: 2 of 4 covered (GraphQL, Redis yes; Kafka, Kubernetes no)
- Responsibilities: 9 of 11 covered
- Reported gaps, never hidden: **Kafka, Kubernetes**

## One bullet, before and after

Before (generic): "Worked on backend services and APIs."

After (tailored, same facts, the posting's own words):
"Built and owned Spring Boot microservices exposing REST APIs over PostgreSQL on
AWS, shipped through Docker and Jenkins CI/CD, including a reporting service
processing 1.2 million records a day."

Nothing was added. The metric was already in the base resume. The wording now
mirrors the posting, and the most relevant work leads.

## The cover letter (under 300 words, real version in the zip)

Opens on Northwind's billing platform specifically, maps the reporting service and
the GraphQL API to the posting's requirements, states the two gaps in one honest
line, and closes with availability. No template opener, no invented enthusiasm.

## The package

```
NorthwindCloud_RemoteUS/
├── Alex_Resume_NorthwindCloud_BackendEngineer.docx
└── Alex_CoverLetter_NorthwindCloud.docx
```

Plus one tracker row: date found, job ID, platform, fit estimate, status
"Ready to Apply".
