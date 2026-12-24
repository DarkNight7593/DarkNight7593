# Juan Rodolfo Inca Acuña

**Computer Science at UTEC** · Lima, Peru · Expected graduation in 2027

## About me

I focus on backend development with Python and Node.js. I’ve built serverless APIs for course enrollment in [Cloud Learning AWS](https://github.com/DarkNight7593/cloud-learning-aws) and automated parking fee calculations and daily reports in [ParkingPro](https://github.com/DarkNight7593/Proyecto-Parking).

I’m especially interested in how databases work under the hood. In [Streaming SQL Lab](https://github.com/DarkNight7593/streaming-sql-lab), I measured how indexes affect PostgreSQL query performance. For [FractalDB](https://github.com/j4guil4r/FractalDB), I added audio similarity search to a database engine I built with my teammates.

**Open to software engineering internships** · [LinkedIn](https://www.linkedin.com/in/juan-rodolfo-inca-acu%C3%B1a-634376356) · [Email](mailto:juan.inca@utec.edu.pe)

## Featured projects

<p><a href="https://github.com/DarkNight7593/cloud-learning-aws/blob/main/docs/images/estudiante.png"><img src="https://raw.githubusercontent.com/DarkNight7593/cloud-learning-aws/main/docs/images/estudiante.png" width="34%" alt="Cloud Learning AWS course catalog"></a> <a href="https://github.com/DarkNight7593/Proyecto-Parking/blob/main/docs/operacion.png"><img src="https://raw.githubusercontent.com/DarkNight7593/Proyecto-Parking/main/docs/operacion.png" width="38%" alt="ParkingPro check-in desk"></a> <a href="https://github.com/DarkNight7593/streaming-sql-lab/blob/main/docs/web-preview.png"><img src="https://raw.githubusercontent.com/DarkNight7593/streaming-sql-lab/main/docs/web-preview.png" width="24%" alt="Streaming SQL Lab query results"></a></p>

### [Cloud Learning AWS](https://github.com/DarkNight7593/cloud-learning-aws) · Course enrollment

I connected a React frontend to five REST APIs backed by AWS Lambda. A single DynamoDB transaction saves each reservation and updates the seat count so the two stay in sync. The local Docker demo includes 90 courses across three institutions.

[Run the local demo](https://github.com/DarkNight7593/cloud-learning-aws#demo-local) · [Architecture](https://github.com/DarkNight7593/cloud-learning-aws#arquitectura-en-aws) · [Reservation logic](https://github.com/DarkNight7593/cloud-learning-aws/blob/main/services/purchases/handlers/main.js#L24-L60) · [Integration tests](https://github.com/DarkNight7593/cloud-learning-aws/blob/main/tests/integration/flow.mjs)

### [ParkingPro](https://github.com/DarkNight7593/Proyecto-Parking) · Parking operations

I built a Python desktop app that calculates parking fees and exports daily totals and monthly revenue charts to Excel. A unique SQLite index enforces **one active session per license plate**, even when two check-ins arrive at once.

[Concurrency test](https://github.com/DarkNight7593/Proyecto-Parking/blob/main/tests/integration/test_database.py#L83-L108) · [Excel export](https://github.com/DarkNight7593/Proyecto-Parking/blob/main/src/parkingpro/infrastructure/reporting/excel_exporter.py) · [Design and testing](https://github.com/DarkNight7593/Proyecto-Parking/blob/main/docs/desarrollo.md)

### [Streaming SQL Lab](https://github.com/DarkNight7593/streaming-sql-lab) · PostgreSQL performance

A teammate and I designed a 19-table schema for a music service. In a 2024 benchmark on 100,000 synthetic records, we added indexes and re-enabled four query planner options. Average execution time for a query about rock albums fell **from 1,111 ms to 209 ms (81.2%)** across ten runs per configuration.

[SQL query](https://github.com/DarkNight7593/streaming-sql-lab/blob/main/benchmark/query_1.sql) · [Benchmark and methodology](https://github.com/DarkNight7593/streaming-sql-lab/blob/main/benchmark/README.md) · [Run the FastAPI demo](https://github.com/DarkNight7593/streaming-sql-lab#probar-la-demo)

## More projects

- **[FractalDB](https://github.com/j4guil4r/FractalDB)** · I integrated audio search into our database engine and FastAPI interface. It uses MFCC features and cosine similarity to find recordings that sound alike. [Experiments with up to 10,000 clips](https://github.com/j4guil4r/FractalDB/blob/main/Proyecto2_BD%20%283%29.pdf)
- **[BQVR](https://github.com/DarkNight7593/Proyecto_ihc-main)** · A VR basketball game for active breaks on Meta Quest, with haptic feedback and multiplayer score synchronization in Unity and C#.

## Tools I use

<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" height="20" width="20" alt="" align="center">&nbsp;Python &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/fastapi/fastapi-original.svg" height="20" width="20" alt="" align="center">&nbsp;FastAPI &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nodejs/nodejs-original.svg" height="20" width="20" alt="" align="center">&nbsp;Node.js &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg" height="20" width="20" alt="" align="center">&nbsp;TypeScript &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original.svg" height="20" width="20" alt="" align="center">&nbsp;React

<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/postgresql/postgresql-original.svg" height="20" width="20" alt="" align="center">&nbsp;PostgreSQL &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/sqlite/sqlite-original.svg" height="20" width="20" alt="" align="center">&nbsp;SQLite &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/amazonwebservices/amazonwebservices-original.svg" height="20" width="20" alt="" align="center">&nbsp;AWS &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/dynamodb/dynamodb-original.svg" height="20" width="20" alt="" align="center">&nbsp;DynamoDB

<img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/git/git-original.svg" height="20" width="20" alt="" align="center">&nbsp;Git &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original.svg" height="20" width="20" alt="" align="center">&nbsp;Docker &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/githubactions/githubactions-original.svg" height="20" width="20" alt="" align="center">&nbsp;GitHub Actions

<!-- Technology icons by Devicon. https://github.com/devicons/devicon/blob/master/LICENSE -->
