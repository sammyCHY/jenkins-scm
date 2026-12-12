# Jenkins SCM Container Demo

A minimal static web page packaged with Docker for practising source control and container build workflows around Jenkins.

## Repository contents

- `index.html` — sample page.
- `Dockerfile` — container build instructions.

## Build the image

From the repository root:

```bash
docker build -t jenkins-scm-demo .
```

To inspect the Dockerfile and adapt the build for a Jenkins job, review the steps before running them. This repository does not include a Jenkinsfile, so pipeline configuration is expected to be supplied by the Jenkins job or added separately.

## Scope

A small learning artifact, not a production service. No deployment or operational outcome is claimed.
