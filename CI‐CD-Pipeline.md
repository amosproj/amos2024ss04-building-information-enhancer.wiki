In order to follow the principles of agile development, thus making the deployment quicker, easier, and fully automatic, we have developed a CI/CD pipeline with its architecture visible in the diagram below. 

### CI-CD Pipeline Architecture

![CI-CD Pipeline](https://github.com/amosproj/amos2024ss04-building-information-enhancer/assets/9498156/beabb447-aed5-40b5-820a-c9873f519c20)


### GitHub Actions

We are taking full advantage of the GitHub Actions workflows, for both pull requests as well as the pushes to the test and production branches, with the specific workflows being run written above. 

- Deploy Production - Build and deploy to the production server the newest Docker container images.
- Deploy Test - Build and deploy to the test server the newest Docker container images.
- Frontend CI - Runs linting and unit test checks for the frontend.
- Backend CI - Runs linting, formatting, and unit test checks for the backend.
- Build Docker Compose - Build the whole Docker Compose file.

### Automatic Deployment

For the deployment of our service (both production and testing), we are using Ubuntu VMs hosted by the [Hetzner](https://www.hetzner.com/de/) hosting provider. When a deploy action is started, all Docker Images are built and uploaded to the `ghcr.io` container images repository, an SSH connection is made, and the newest container images are pulled and deployed by the appropriate server. The servers are restricted to only allow incoming connections for HTTP, HTTPS, and SSH protocols.

### Sprint Candidate

During each sprint development, new features are created on separate development branches and pull-requested to the `sprint-release` branch. This branch is restricted to only accepting pull requests, including the need for all passed actions and at least a single peer review.

Additionally, a new release candidate is created (located on the branch `sprint-release`) with a decision to either release it or not for that given sprint. If the candidate is released it is automatically deployed to our test server, if not it waits for the next sprint. Therefore, the `sprint-release` branch contains the newest and latest changes to the product and can be viewed [here](http://test.amos.b-ci.de/).

### Production Release

For the production system located at the `main` branch, we plan to release it at least twice, for the mid-term presentation as well as for the final presentation of the project. To do so, a pull request is created for the most recent sprint candidate. This branch is restricted to only accepting pull requests, including the need for all passed actions and at least a single peer review.

 More releases are also possible, when the product is tested enough and contains enough meaningful updates from the previous production release. The production system can be viewed [here](http://prod.amos.b-ci.de/).



