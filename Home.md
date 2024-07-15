<div align="center">
  <div align="center" style="background-color:#0d1117; padding-bottom: 20px; border-radius:10px">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://github.com/amosproj/amos2024ss04-building-information-enhancer/blob/main/Deliverables/sprint-01/team-logo.png?raw=true">
        <source media="(prefers-color-scheme: light)" srcset="https://github.com/amosproj/amos2024ss04-building-information-enhancer/blob/main/Deliverables/sprint-01/team-logo-black.png?raw=true">
        <img src="https://github.com/amosproj/amos2024ss04-building-information-enhancer/blob/main/Deliverables/sprint-01/team-logo.png?raw=true" width="400" alt="Code.ing Group Logo">
    </picture>
    </br>
  </div>
  <h1 style="padding:15px;border-bottom: 0;">Building Information Enhancer (AMOS SS 2024)</h1>
</div>

Welcome to the `Building Information Enhancer` project wiki! Here you can find all the relevant information about the project's architecture and its APIs. To read more about a specific topic, browse the sidebar or use the quick links below. 

### Quick Links
  - [System Architecture](https://github.com/amosproj/amos2024ss04-building-information-enhancer/wiki/System-Architecture) - The main architecture of the system, including all its components, communication between them, and a list of available API endpoints.
    - [Frontend](https://github.com/amosproj/amos2024ss04-building-information-enhancer/wiki/System-Architecture#-frontend) - A detailed description of the frontend.
    - [API Gateway](https://github.com/amosproj/amos2024ss04-building-information-enhancer/wiki/System-Architecture#%EF%B8%8F-api-gateway) - A detailed description of the API gateway, used for communication with the Frontend.
    - [Metadata Database](https://github.com/amosproj/amos2024ss04-building-information-enhancer/wiki/System-Architecture#-metadata-database) - A detailed description of our metadata database, used for storing information about available datasets.
    - [API Composer](https://github.com/amosproj/amos2024ss04-building-information-enhancer/wiki/System-Architecture#-api-composer) - A detailed description of the API Composer, used to query DBs and aggregate data between datasets.
    - [Geospatial Databases](https://github.com/amosproj/amos2024ss04-building-information-enhancer/wiki/System-Architecture#-api-composer) - A detailed description of the main databases used for storing the datasets.
    - [Data Pipeline](https://github.com/amosproj/amos2024ss04-building-information-enhancer/wiki/Data-Pipeline) - A detailed description of our data pipeline, used to ingest datasets into the DB.
  - [CI-CD Pipeline](https://github.com/amosproj/amos2024ss04-building-information-enhancer/wiki/CI%E2%80%90CD-Pipeline) - The description and the diagram of the CI-CD pipeline of the project.
  - [Meeting notes](https://github.com/amosproj/amos2024ss04-building-information-enhancer/wiki/Meeting-notes) - An archive of our meeting notes from our team meetings.
  - [Design Documents Archive](https://github.com/amosproj/amos2024ss04-building-information-enhancer/wiki/Design-Documents-Archive) - An archive of our outdated design documents.

## Technology Stack
A short description of the main technologies we use for the project. For a more detailed list, read our [Software Bill of Material](https://drive.google.com/file/d/1CPA89OGH_Cr0poRdWhUKLSSHlUuKb8Fm/view).

- Backend
  - `C#` - backend programming language
  - `.NET` - backend framework 
  - `SQL` database - main database to use, with other databases possible in the future, such as MongoDB and others.
- Frontend
  - `Typescript` - frontend programming language
  - `React` - frontend framework
  - `Vite` -  build tool for faster and leaner development experience for modern web projects 
  - `Apache HTTP Server` - web server for serving frontend files
  - `Material UI` - components library for easier development of frontend
- DevOps (CI/CD Pipeline)
  - `Docker` - deployment of both frontend and backend as containers
  - `Docker Compose` - management of multiple Docker images
  - `GitHub Actions` - CI/CD automatic functions on push/pull requests
  - `Eslint` - frontend linting
  - `Backend Unit Tests & linting` Dotnet 
  - `Hetzner Hosting` - Ubuntu servers for test and production environments

