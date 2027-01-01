# Jalan

A web-based pedestrian network mapping and validation platform using OpenStreetMap, geospatial analysis and field observations.

**Pilot study:** Pasar Ulu Tiram, Johor, Malaysia

## Table of Contents

- [About](#about)
- [Project Status](#project-status)
- [Problem and Objectives](#problem-and-objectives)
- [Study Area and Scope](#study-area-and-scope)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Architecture Overview](#architecture-overview)
- [Getting Started](#getting-started)
- [Data Sources and Attribution](#data-sources-and-attribution)
- [Testing](#testing)
- [License](#license)
- [Contributing / Contact](#contributing--contact)

## About

Jalan is an MSc CSM500 project exploring how geospatial technologies and software engineering can be used to identify and assess potential pedestrian network connectivity problems.

The platform aims to combine OpenStreetMap data, pedestrian network analysis and field observations to help users investigate potential gaps, disconnected paths and unusually long walking detours.

The initial implementation focuses on a pilot area within 500 metres of Pasar Ulu Tiram, Johor, Malaysia.

## Project Status

This project is currently under development.

The repository initially contains project documentation and will progressively include the application, data-processing components and testing workflows.

Features and findings will be documented as they are implemented and evaluated.

## Problem and Objectives

Pedestrian network data may contain missing, incomplete or inaccurate information. As a result, a mapped walking network may not fully represent the physical pedestrian environment.

Jalan aims to provide a technical platform for identifying potential connectivity issues and supporting their verification through field observations.

Further details:

- [Problem Statement](docs/problem-statement.md)
- [Project Objectives](docs/objectives.md)

## Study Area and Scope

The initial pilot study covers an area within 500 metres of Pasar Ulu Tiram, Johor, Malaysia.

The project is designed with the potential for wider geographical application, but field validation and evaluation will initially focus on the pilot area.

OpenStreetMap is used as an initial data source rather than ground truth. Network analysis results represent candidate findings that require further verification.

The platform is not intended to replace professional urban planning, civil engineering or transportation assessments.

## Features

### Planned

- Interactive pedestrian network map.
- Geospatial data processing and visualisation.
- Identification of potential pedestrian network connectivity issues.
- Recording and management of field observations.
- Validation and review of submitted observations.

Features will be updated as development progresses.

## Technology Stack

The following technologies are being considered for the project:

- **Backend:** ASP.NET Core
- **Database:** PostgreSQL with PostGIS
- **Map visualisation:** Leaflet
- **Source control:** Git and GitHub

Additional technologies will be selected based on implementation and technical requirements.

## Architecture Overview

The proposed system will integrate a web application, geospatial database, OpenStreetMap data and a pedestrian network analysis workflow.

Detailed architecture documentation will be added as the system design develops.

See [Architecture Overview](docs/architecture.md).

## Getting Started

Setup instructions will be provided once the initial application and database structure have been implemented.

The instructions will cover:

- Required development tools and dependencies.
- Repository setup.
- Database configuration.
- Application build and execution.
- Initial geospatial data import.

## Data Sources and Attribution

OpenStreetMap is the initial source of pedestrian network data for this project.

OpenStreetMap data is available under the Open Database Licence (ODbL).

© OpenStreetMap contributors.

Further information about data sources, extraction methods, processing and licensing is available in [Data Sources](docs/data-sources.md).

## Testing

Automated tests and testing instructions will be added as the application is developed.

Testing will cover relevant application components, data-processing operations and pedestrian network analysis.

## License

The application source code is intended to be released under the MIT License.

OpenStreetMap data and other third-party datasets remain subject to their respective licences and usage conditions.

See [LICENSE](LICENSE) for the application code licence.

## Contributing / Contact

This repository is developed as part of an MSc CSM500 project.

Suggestions, technical feedback and issue reports can be submitted through GitHub Issues.

Additional contribution guidelines may be introduced as the project develops.