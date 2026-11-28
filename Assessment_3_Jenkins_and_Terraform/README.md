# MediFlow Assignment 3 Submission

- `MediFlow Assignment 3 Technical Report.pdf` describes the verified Jenkins and Terraform workflows.
- `Jenkinsfile` defines the pipeline. `deploy/jenkins-staging.cjs`, `Dockerfile`, `compose.yaml`, and the Nginx configuration support staging deployment. The application source is in the linked repository.
- `terraform/` contains the infrastructure configuration, instance bootstrap, and provider lock file.
- `execution-evidence/` contains the Jenkins and AWS screenshots and selected command output.
- `SUBMISSION.txt` contains the repository, Jenkinsfile, and video links for the submission form.

The local Jenkins agent uses Node.js 22, Git, and Docker Compose. Set `MEDIFLOW_CI_ENV_FILE` on the agent to a local file with persistent, independently generated hexadecimal `POSTGRES_PASSWORD` and `JWT_SECRET` values. Staging uses port 8096 and an isolated Compose project. The Terraform run documented in the report used AWS separately on 21 November 2026.

[GitHub branch](https://github.com/Vanshika6605/MedicalDeliveryPlatform/tree/activity-3-mediflow)

[Recorded demonstration](https://docs.google.com/videos/d/1lKiBokOI-DR5rvtLEYwV81z8hxEt1CC4XiDuYBd6Tsg/play?usp=sharing)
