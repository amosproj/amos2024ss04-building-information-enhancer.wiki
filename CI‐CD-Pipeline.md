## 🔗 CI-CD Pipeline Architecture

To follow the agile development principles (thus making the deployment quicker, easier, and fully automatic) we have developed a CI/CD pipeline visible in the diagram below. 


![CI-CD Pipeline](https://github.com/amosproj/amos2024ss04-building-information-enhancer/assets/9498156/2e75425a-6b48-4cdf-aaf8-4db79de532e6)

## ▶️ GitHub Actions

We are taking full advantage of the following GitHub Actions workflows: 

- Pull requests to the restricted branches (`main` and `sprint-release`):
  - Frontend CI - Runs linting and test checks for the frontend service.
  - Backend CI - Runs linting, formatting, and test checks for the backend service.
  - Build Docker Compose - Test if the Build of the whole Docker Compose file works.

- On new `sprint-XX-release` or `sprint-xx-release-candidate` tags:
  - Publish and deploy Production Env. - Build and publish the newest Docker images and deploy them to the production environment Ubuntu server.
  - Publish and deploy Test Env. - Build and publish the newest Docker images and deploy them to the test environment Ubuntu server.


## 🚀 Automatic Deployment

For the deployment of our service (both production and testing), we are using Ubuntu VMs hosted by the [Hetzner](https://www.hetzner.com/de/) provider. When a deploy action is started, all Docker Images are built and published to the `ghcr.io` container images repository of the `amosproj/amos2024ss04-building-information-enhancer` repository. Then, an SSH connection is made, and the appropriate server pulls and deploys the newest container images using the Docker Compose file. The servers are restricted to only allow incoming connections for HTTP, HTTPS, and SSH protocols.

## 🧹 Sprint Release Candidate

During each sprint development, new features are created on separate development branches and pull-requested to the `sprint-release` branch. This branch is restricted to only accepting pull requests, including the need for all passed actions and at least a single peer review.

Additionally, the Release Manager creates a new `release-candidate` tag, automatically starting the aforementioned deploy workflow to the test environment. Therefore, the `sprint-release` branch contains the newest and latest changes to the product and can be viewed [here](http://test.amos.b-ci.de/) and is tagged as a `sprint-XX-release-candidate` each sprint. 

## 💻 Production Release

The production system is located at the `main` branch. Similarly to the release candidate, when a new `sprint-xx-release` tag is created updated, an appropriate workflow is called and the changes are deployed to the production server. Again, the `main` branch is restricted to only accepting pull requests, including the need for all passed actions and at least a single peer review. The production system can be viewed [here](http://prod.amos.b-ci.de/).



