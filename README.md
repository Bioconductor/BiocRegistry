# BiocRegistry

A client for the Bioconductor package registry (experimental).

The registry serves package metadata, reverse dependencies, r-universe check
results and propagation decisions as a few JSON files per Bioconductor
version. BiocRegistry is a client for developers of tools built on the
registry: it returns the package index as a tidy table, the check and
propagation data as parsed and as tables, one package's registry record,
build-job details, and low-level helpers for any other GET endpoint. There
is no need to download and parse `VIEWS`, `PACKAGES` or
`BUILD_STATUS_DB.txt`.

**Status:** experimental. The registry is a shadow deployment and its
hostname will change; set the `BiocRegistry.url` option or the
`BIOCREGISTRY_URL` environment variable to point at another registry.

## Installation

```r
## install.packages("remotes")
remotes::install_github("Bioconductor/BiocRegistry")
```

## Features

### Bioconductor versions

* `biocRegistryVersions()`: every Bioconductor version the registry knows,
  with its R version and role (`"release"`, `"devel"`).
* Every `version` argument accepts a version number (`"3.24"`),
  `"release"`, `"devel"` or a branch name (`"RELEASE_3_24"`); the resolved
  number is kept in the result's `"version"` attribute.

### Package index

* `biocPkgIndex()`: package metadata and dependencies for one Bioconductor
  version as a tidy `tibble`, one row per package, with reverse
  dependencies (`dependsOnMe`, `importsMe`, `suggestsMe`, `linksToMe`) as
  list columns. Covers the `software`, `data-experiment`,
  `data-annotation`, `workflows` and `books` repositories, fetched in
  parallel with one small request each. An alternative to
  `BiocPkgTools::biocPkgList()`.

### Check results and propagation decisions

* `biocChecksData()`: the registry's `checks.json` as parsed: per package,
  the r-universe check result of every build configuration, the
  propagation (gate) decision and its rules, the current publication and
  any newer build that failed.
* `biocCheckResults()`: a table of check results, one row per package and
  build configuration.
* `biocGateDecisions()`: a table of gate decisions, one row per package and
  gate rule, showing which packages are blocked from propagating and why.
* Both table functions accept the result of `biocChecksData()` as
  `checks =`, so the file is fetched only once.

### One package's record

* `biocPkgRegistryInfo()`: a package's repository, current publication,
  publication history, latest gate decisions and check entry, with a
  printed summary; says why a package is not published.

### r-universe build jobs

* `biocJob()`: a build job's record, including its sibling jobs and the
  last passing job of the same configuration.
* `biocJobCheckLog()`: the lines of a captured file such as `00check.log`,
  `00install.out`, a test's `.Rout` or `00BiocCheck.log`.
* `biocJobBuildEnv()`: the container image, repositories and dependency
  versions a job was built against.
* `biocJobDepsDiff()`: the dependencies whose versions changed since the
  last passing job, to help find what broke a build.

### Low-level access

* `registryJSON()`: any other GET endpoint, parsed, with the same base URL,
  user agent, timeout, retries and error handling; `NULL` for a 404.
* `registryURL()`: the registry's base URL in use.
* `registryVersion()`: the version number that `"release"`, `"devel"` or a
  branch name resolves to.

### Behaviour

* **Configurable base URL:** the `BiocRegistry.url` option, then the
  `BIOCREGISTRY_URL` environment variable, then the default.
* **No caching:** every call fetches current data; the files are small and
  parse quickly. Long-running consumers (e.g. Shiny apps) should cache
  results themselves.
* **Classed errors:** HTTP errors other than 404 and network failures raise
  a `biocregistry_error` condition with `status` and `url` fields.

## Usage

```r
library(BiocRegistry)

## package index, with reverse dependencies as list columns
idx <- biocPkgIndex("release", "software")

## r-universe check results and propagation decisions, fetched once
x <- biocChecksData("release", "software")
x$software$limma$gate$propagate
res <- biocCheckResults(packages = "limma", checks = x)
gate <- biocGateDecisions(checks = x)
gate[!gate[["ok"]], c("Package", "rule", "detail")]

## one package's registry record
biocPkgRegistryInfo("limma")

## build jobs: check log and dependency changes since the last pass
job <- res$job[res$config == "linux-release-x86_64"]
head(biocJobCheckLog(job))
biocJobDepsDiff(job)

## any other GET endpoint
registryJSON(paste0("api/v1/packages/", registryVersion(), "/limma"))
```

See the vignette, `vignette("BiocRegistry")`, for a longer walkthrough.
