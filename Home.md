[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_VCD-Generator&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_VCD-Generator)
[![Code Smells](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_VCD-Generator&metric=code_smells)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_VCD-Generator)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_VCD-Generator&metric=coverage)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_VCD-Generator)
[![Duplicated Lines (%)](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_VCD-Generator&metric=duplicated_lines_density)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_VCD-Generator)
[![Lines of Code](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_VCD-Generator&metric=ncloc)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_VCD-Generator)
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_VCD-Generator&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_VCD-Generator)
[![Reliability Rating](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_VCD-Generator&metric=reliability_rating)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_VCD-Generator)
[![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_VCD-Generator&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_VCD-Generator)
[![Technical Debt](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_VCD-Generator&metric=sqale_index)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_VCD-Generator)
[![Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_VCD-Generator&metric=vulnerabilities)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_VCD-Generator)

# VCD Generator

The **VCD-Generator** is a commandline application that creates `Verification Control Documents` that reports on the verification status of requirements based on NUnit test results. This is done by:
  - Reading a list of requirements from an Excel spreadsheet
  - Reading the NUnit test results
  - Matching test-cases to requirements
  - generating the report

# Installation

The **VCD-Generator** can be installed as a dotnet tool from https://nuget.org. 

> dotnet tool install --global vcdg

# Run

Run the following command:

> vcdg --requirements-file requirements.xlsx --source-directory . -o results.xlsx

Or in short form:

> vcdg -rf requirements.xlsx -sd . -o results.xlsx

# Build Status

GitHub actions are used to build and test the library

Branch | Build Status
------- | :------------
Master | ![Build Status](https://github.com/RHEAGROUP/VCD-Generator/actions/workflows/CodeQuality.yml/badge.svg?branch=master)
Development | ![Build Status](https://github.com/RHEAGROUP/VCD-Generator/actions/workflows/CodeQuality.yml/badge.svg?branch=development)

# License

The VCD-Generator libraries are provided to the community under the Apache License 2.0.

# Contributions

Contributions to the code-base are welcome. However, before we can accept your contributions we ask any contributor to sign the Contributor License Agreement (CLA) and send this digitaly signed to s.gerene@rheagroup.com. You can find the CLA's in the CLA folder.