R, CRAN, RStudio Server versions correspondance
================

In order to get coherent versioned Rocker containers, versions of R, R
packages, RStudio Server, and TeX packages are match on a time scale by
default.

For information about old images with 3.X.X tags, please check [the
`rocker-org/rocker-versioned`
repository](https://github.com/rocker-org/rocker-versioned/blob/master/VERSIONS.md).

## Rules

- For the base image, select the latest Ubuntu LTS version that is more
  than 90 days old at the release date of that R version.
  - The images for R 4.0.0 and R 4.0.1, which were released within 90
    days of the release of Ubuntu 20.04, are based on Ubuntu 20.04
    because the latest Ubuntu LTS was selected without setting an
    interval at that time.
- CRAN date is the date of the last CRAN snapshot in the era when that R
  version was the latest.
  - If that R version is the latest, the CRAN date will not be set and
    the latest packages will always be installed.
- RStudio version is the latest stable RStudio version of the era when
  that R version was the latest.
  - If a new RStudio is released when that R version is the latest, the
    configuration will be updated to install the new RStudio.
- CTAN date is the day before the next R version release date.
  - If that R version is the latest, the CTAN date will not be set and
    the latest packages will always be installed.

## Versions

| R version | R release date | Ubuntu version | CRAN date  | RStudio version | cctu version |
|:----------|:---------------|:---------------|:-----------|:----------------|:-------------|
| 4.3.0     | 2023-04-21     | 22.04 LTS      | 2023-06-15 | 2023.06.0+421   | v0.7.4       |
| 4.3.1     | 2023-06-16     | 22.04 LTS      | 2023-10-30 | 2023.09.1+494   | v0.7.4       |
| 4.3.2     | 2023-10-31     | 22.04 LTS      | 2024-02-28 | 2023.12.0+369   | V0.7.6       |
| 4.3.3     | 2024-02-29     | 22.04 LTS      | 2024-04-23 | 2023.12.1+402   | V0.7.6       |
| 4.4.0     | 2024-04-24     | 22.04 LTS      |            | 2024.04.0+735   | V0.7.6       |

*Note: This table was generated from the latest definition files in the
source repository, so the container images that were built and pushed
may have different values set. Please check the individual reports on
this wiki for the actual contents of the images.*
