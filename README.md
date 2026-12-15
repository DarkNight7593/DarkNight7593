# Juan Rodolfo Inca Acuña

**Computer Science @ UTEC**  
Software Engineering · Database Systems · Full-Stack Development · AWS Cloud Architecture

Lima, Peru · Open to internship opportunities

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/juan-rodolfo-inca-acu%C3%B1a-634376356) [![Email](https://img.shields.io/badge/Email-334155?style=flat-square&logo=maildotru&logoColor=white)](mailto:juan.inca@utec.edu.pe)

## About me

I'm a Computer Science student at Universidad de Ingeniería y Tecnología (UTEC), building software that addresses practical problems. My focus is on backend engineering, database design and query performance, and AWS cloud architecture.

I enjoy working across the software stack, from data models and business logic to user interfaces and infrastructure. My projects emphasize maintainable architecture, data integrity, automated testing and reproducible environments.

## Featured projects

### [Cloud Learning AWS](https://github.com/DarkNight7593/cloud-learning-aws)
**Cloud architecture · Full-stack development**

Multi-tenant course enrollment platform with student, instructor and administrator portals. Its architecture combines EC2-based web delivery with serverless backend services.

- Five REST APIs and 32 Lambda functions (29 HTTP handlers and three event consumers), implemented in Python and Node.js.
- Application Load Balancer, EC2 instances across two availability zones, and seven CloudFormation stacks defined with Serverless Framework.
- Six DynamoDB tables and four global secondary indexes, transactional enrollments and event-driven synchronization with Elasticsearch and S3. React/TypeScript frontend and Docker-based local demo with automated CI tests.

**Stack:** AWS, Python, Node.js, React, TypeScript, DynamoDB, Elasticsearch, Docker.

[Architecture & deployment](https://github.com/DarkNight7593/cloud-learning-aws#arquitectura-en-aws) · [Data model](https://github.com/DarkNight7593/cloud-learning-aws/blob/main/docs/database.md) · [Automated checks](https://github.com/DarkNight7593/cloud-learning-aws/actions)

<details>
<summary>Application preview</summary>

![Cloud Learning student portal](https://raw.githubusercontent.com/DarkNight7593/cloud-learning-aws/main/docs/images/estudiante.png)

</details>

### [ParkingPro](https://github.com/DarkNight7593/Proyecto-Parking)
**Applied software engineering · Business operations**

Desktop application for managing vehicle check-ins, parking fees, payments, tickets and income reports. A layered architecture separates business rules, application logic, persistence and the user interface.

- Atomic SQLite transactions and unique indexes prevent duplicate active parking sessions; integration tests cover concurrent operations.
- Automated Excel reporting provides period-based revenue summaries and charts.

**Stack:** Python, SQLite, CustomTkinter, openpyxl, pytest.

[Architecture & testing](https://github.com/DarkNight7593/Proyecto-Parking/blob/main/docs/desarrollo.md)

<details>
<summary>Application preview</summary>

![ParkingPro operations screen](https://raw.githubusercontent.com/DarkNight7593/Proyecto-Parking/main/docs/operacion.png)

</details>

### [Streaming SQL Lab](https://github.com/DarkNight7593/streaming-sql-lab)
**Relational databases · SQL performance**

Collaborative academic project with a 19-table PostgreSQL relational model, normalization, referential integrity, joins, views and PL/pgSQL triggers.

- Evaluated B-tree and hash indexes using EXPLAIN ANALYZE on datasets of up to one million synthetic records.
- In the 2024 academic experiment at 100,000 records, one query decreased from 1,111.29 ms to 209.13 ms (81.2% reduction with indexes and planner adjustments).
- Interactive FastAPI demo for exploring the schema, running SQL queries and inspecting execution plans.

**Stack:** PostgreSQL, SQL, PL/pgSQL, FastAPI, Docker.

[Data model](https://github.com/DarkNight7593/streaming-sql-lab/blob/main/docs/data-model.md) · [Benchmark](https://github.com/DarkNight7593/streaming-sql-lab/tree/main/benchmark) · [Academic report](https://github.com/DarkNight7593/streaming-sql-lab/blob/main/docs/informe-academico-2024.pdf)

### [FractalDB](https://github.com/j4guil4r/FractalDB)
**Database internals · Information retrieval**

Collaborative database engine with a SQL parser, disk-based storage, B+ trees, ISAM, R-trees and extendible hashing. Supports text and multimedia retrieval.

My contribution focused on audio retrieval: MFCC feature extraction, inverted indexes and K-nearest-neighbor (KNN) search with cosine similarity, integrated into the database engine and FastAPI interface.

**Stack:** Python, SQL, FastAPI, NumPy, Librosa.

### [BQVR](https://github.com/DarkNight7593/Proyecto_ihc-main)
**Interactive software · Virtual reality**

Basketball simulator for active breaks on Meta Quest. C# controllers handle physics-based interactions, collision detection, haptic feedback and round-state management, with multiplayer score synchronization through Unity Netcode.

**Stack:** C#, Unity, Meta XR SDK, Unity Netcode.

[Installation & APK](https://github.com/DarkNight7593/Proyecto_ihc-main#readme)

## Technical skills

### Programming languages

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmIiBzdHJva2Utd2lkdGg9IjIuMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48ZWxsaXBzZSBjeD0iMTIiIGN5PSI1IiByeD0iOCIgcnk9IjMiLz48cGF0aCBkPSJNNCA1djE0YzAgMS43IDMuNiAzIDggM3M4LTEuMyA4LTNWNU00IDEyYzAgMS43IDMuNiAzIDggM3M4LTEuMyA4LTMiLz48L3N2Zz4%3D&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-B58B00?style=flat-square&logo=javascript&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

### Software development

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![React](https://img.shields.io/badge/React-087EA4?style=flat-square&logo=react&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css&logoColor=white) ![CustomTkinter](https://img.shields.io/badge/CustomTkinter-1F6AA5?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmIiBzdHJva2Utd2lkdGg9IjIuMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cmVjdCB4PSIyIiB5PSI0IiB3aWR0aD0iMjAiIGhlaWdodD0iMTYiIHJ4PSIyIi8%2BPHBhdGggZD0iTTIgOWgyMG0tMTYtMmguMW0zIDBoLjEiLz48L3N2Zz4%3D&logoColor=white)

### Database systems

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmIiBzdHJva2Utd2lkdGg9IjIuMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48ZWxsaXBzZSBjeD0iMTIiIGN5PSI1IiByeD0iOCIgcnk9IjMiLz48cGF0aCBkPSJNNCA1djE0YzAgMS43IDMuNiAzIDggM3M4LTEuMyA4LTNWNU00IDEyYzAgMS43IDMuNiAzIDggM3M4LTEuMyA4LTMiLz48L3N2Zz4%3D&logoColor=white) ![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white) ![pgAdmin](https://img.shields.io/badge/pgAdmin-336791?style=flat-square&logo=postgresql&logoColor=white)

### AWS cloud & infrastructure

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmIiBzdHJva2Utd2lkdGg9IjIuMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNNiAxOGE1IDUgMCAwIDEtLjQtMTBBNyA3IDAgMCAxIDE5IDEwYTQgNCAwIDAgMS0xIDhaIi8%2BPC9zdmc%2B&logoColor=white) ![Lambda](https://img.shields.io/badge/Lambda-C77D0A?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmIiBzdHJva2Utd2lkdGg9IjIuMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNNSAzaDRsOSAxOGg0TTEzIDExIDUgMjEiLz48L3N2Zz4%3D&logoColor=white) ![EC2](https://img.shields.io/badge/EC2-C77D0A?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmIiBzdHJva2Utd2lkdGg9IjIuMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cmVjdCB4PSI1IiB5PSI1IiB3aWR0aD0iMTQiIGhlaWdodD0iMTQiIHJ4PSIyIi8%2BPHJlY3QgeD0iOSIgeT0iOSIgd2lkdGg9IjYiIGhlaWdodD0iNiIvPjxwYXRoIGQ9Ik05IDJ2M202LTN2M005IDE5djNtNi0zdjNNMiA5aDNtLTMgNmgzbTE0LTZoM20tMyA2aDMiLz48L3N2Zz4%3D&logoColor=white) ![VPC](https://img.shields.io/badge/VPC-6945AF?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmIiBzdHJva2Utd2lkdGg9IjIuMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cmVjdCB4PSIyIiB5PSIxNSIgd2lkdGg9IjYiIGhlaWdodD0iNiIgcng9IjEiLz48cmVjdCB4PSIxNiIgeT0iMTUiIHdpZHRoPSI2IiBoZWlnaHQ9IjYiIHJ4PSIxIi8%2BPHJlY3QgeD0iOSIgeT0iMyIgd2lkdGg9IjYiIGhlaWdodD0iNiIgcng9IjEiLz48cGF0aCBkPSJNMTIgOXYzSDV2M203LTNoN3YzIi8%2BPC9zdmc%2B&logoColor=white) ![ALB](https://img.shields.io/badge/ALB-6945AF?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmIiBzdHJva2Utd2lkdGg9IjIuMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNMTIgMnY4TTEyIDEwSDV2OW03LTloN3Y5TTIgMTZsMyAzIDMtM204IDAgMyAzIDMtMyIvPjwvc3ZnPg%3D%3D&logoColor=white) ![API Gateway](https://img.shields.io/badge/API%20Gateway-C82D70?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmIiBzdHJva2Utd2lkdGg9IjIuMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNOSA0SDR2MTZoNW02LTE2aDV2MTZoLTVNNyAxMmgxMG0tMy0zIDMgMy0zIDMiLz48L3N2Zz4%3D&logoColor=white) ![S3](https://img.shields.io/badge/S3-569A31?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmIiBzdHJva2Utd2lkdGg9IjIuMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48ZWxsaXBzZSBjeD0iMTIiIGN5PSI1IiByeD0iOSIgcnk9IjMiLz48cGF0aCBkPSJtMyA1IDMgMTVjMyAyIDkgMiAxMiAwbDMtMTUiLz48L3N2Zz4%3D&logoColor=white) ![CloudFormation](https://img.shields.io/badge/CloudFormation-C82D70?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmIiBzdHJva2Utd2lkdGg9IjIuMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJtMTIgMiAxMCA1LTEwIDVMMiA3Wm0tMTAgMTAgMTAgNSAxMC01TTIgMTdsMTAgNSAxMC01Ii8%2BPC9zdmc%2B&logoColor=white) ![DynamoDB Streams](https://img.shields.io/badge/DynamoDB%20Streams-4053D6?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmIiBzdHJva2Utd2lkdGg9IjIuMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNMiA2aDE1bS0zLTMgMyAzLTMgM00yIDEyaDIwbS0zLTMgMyAzLTMgM00yIDE4aDE1bS0zLTMgMyAzLTMgMyIvPjwvc3ZnPg%3D%3D&logoColor=white) ![Serverless Framework](https://img.shields.io/badge/Serverless%20Framework-E42535?style=flat-square&logo=serverless&logoColor=white)

### Engineering tools

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-444444?style=flat-square&logo=linux&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

### Interactive systems

![Unity](https://img.shields.io/badge/Unity-222222?style=flat-square&logo=unity&logoColor=white) ![Meta XR](https://img.shields.io/badge/Meta%20XR-0668E1?style=flat-square&logo=meta&logoColor=white) ![Unity Netcode](https://img.shields.io/badge/Unity%20Netcode-444444?style=flat-square&logo=unity&logoColor=white)

**Engineering foundations:** Object-oriented programming, layered architecture, modular design, REST APIs, unit and integration testing, ER modeling, normalization, transactions, indexing and SQL query optimization.

## Currently exploring

- Database administration, performance tuning and storage engines.
- AWS solution architecture, reliability and event-driven systems.
- Backend system design and maintainable software.

## Education

**Universidad de Ingeniería y Tecnología (UTEC)** — Computer Science  
2023–2027 (expected) · Lima, Peru
