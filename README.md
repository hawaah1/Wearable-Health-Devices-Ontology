
# Wearable Health Devices Ontology

![Domain](https://img.shields.io/badge/Domain-Health_Informatics-795548?style=flat-square)
![Tool](https://img.shields.io/badge/Tool-Protégé-A67B5B?style=flat-square)
![Language](https://img.shields.io/badge/Language-Python-8B7355?style=flat-square)
![Framework](https://img.shields.io/badge/Framework-OWL-D2B48C?style=flat-square)
![Format](https://img.shields.io/badge/Format-RDF-967259?style=flat-square)

## Project Overview

This project presents an ontology of wearable health
devices designed to represent relationships between
medical devices, sensors, health data, users, healthcare
providers, and health conditions.

The ontology was developed using Protégé and OWL,
with Python-based analysis to explore class hierarchies,
instances, object properties, and semantic relationships.

## Objectives

- Develop a structured knowledge representation of
  wearable health devices.
- Define relationships between devices, sensors,
  users, and healthcare data.
- Explore semantic reasoning using DL queries.
- Extract and analyze ontology components using Python.
- Support semantic interoperability in healthcare.

## Tools & Technologies

- Protégé
- Web Ontology Language (OWL)
- Resource Description Framework (RDF)
- Python
- Pandas
- Description Logic (DL)
- OntoGraf

## Ontology Architecture

![Ontology Architecture](Visualizations/Ontograph.png)

The ontology represents concepts related to:

- Wearable devices and sensors
- Physiological and health data
- Healthcare providers and users
- Health conditions and alerts
- Applications and connectivity
- Security and data transmission
- Device maintenance and manufacturing

## Ontology Statistics

![Subclasses](https://img.shields.io/badge/Subclasses-109-967455?style=for-the-badge)
![Instances](https://img.shields.io/badge/Instances-50-A67B5B?style=for-the-badge)
![Object Properties](https://img.shields.io/badge/Object_Properties-24-8B7355?style=for-the-badge)
![Queries](https://img.shields.io/badge/Queries-10-795548?style=for-the-badge)


## Semantic Relationships

| Domain | Object Property | Range |
|---|---|---|
| Device | hasSensor | Sensor |
| Sensor | measures | Data |
| Sensor | detects | HealthCondition |
| Device | monitors | Data |
| Device | notifies | User |
| Data | analyzedBy | HealthcareProvider |
| Device | transmits | Data |
| User | performs | Activity |

## Description Logic Queries

Description Logic queries were used to explore
the ontology's hierarchical structure and instances.

- [Direct subclasses](Visualizations/DL-Direct-Subclasses.png)
- [Subclasses](Visualizations/DL-Subclasses.png)
- [Individual instances](Visualizations/DL-Instances.png)

## Python-Based Ontology Analysis

Python and Pandas were used to extract, organize,
and analyze ontology components.

| Query | Analysis | Results |
|---|---|---|
| 1–2 | Subclass counts and individual instances | [View](Query-Results/Query-01-02.png) |
| 3 | Equivalent class extraction | [View](Query-Results/Query-03.png) |
| 4 | Instance distribution | [View](Query-Results/Query-04.png) |
| 5 | Object property extraction | [View](Query-Results/Query-05.png) |
| 6–7 | Domain and range analysis | [View](Query-Results/Query-06-07.png) |
| 8–9 | Empty subclasses and data assertion exploration | [View](Query-Results/Query-08-09.png) |
| 10 | Equivalent class component analysis | [View](Query-Results/Query-10.png) |

## Key Findings

- Data contained the largest number of subclasses (12).
- HealthCondition contained seven subclasses.
- Activity contained six subclasses.
- Adult contained four individual instances.
- Application was identified as the most frequent
  object property range by the Python query.

## Ontology Files

- [RDF/XML Ontology](Ontology/Wearable-Health-Devices.rdf)
- [OWL Functional Syntax](Ontology/Wearable-Health-Devices.ofn)

The ontology files can be opened using Protégé
for further exploration and semantic analysis.

## Healthcare Applications

This ontology illustrates potential applications in:

- Remote patient monitoring
- Digital health systems
- Chronic disease management
- Clinical decision support
- Healthcare data interoperability
- Wearable device integration

## Skills Demonstrated

Ontology Engineering · Semantic Modeling ·
Knowledge Representation · Healthcare Informatics ·
Python Programming · Data Analysis ·
Description Logic · Data Interoperability

---

*Graduate Academic Project | M.S. Health Informatics | 2025*
