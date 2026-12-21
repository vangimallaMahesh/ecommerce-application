# E-commerce Application CI/CD — Jenkins, SonarQube, Trivy, Docker, Kubernetes and Argo CD

This is the **application repository**, separate from `ecommerce-infrastructure`. It contains a small Java Spring Boot app, Dockerfile, Jenkins pipeline and Kubernetes manifests.

**As requested, this repository does not contain a separate Argo CD Application YAML.** Create the Argo CD Application in the Argo CD UI. Kubernetes Deployment and Service manifests are kept under `k8s/`.

## Architecture

```text
Developer → GitHub application repo → Webhook → Jenkins
                                      |
                         Maven test/package
                                      |
                           SonarQube + Quality Gate
                                      |
                                Docker build
                                      |
                                 Trivy scan
                                      |
                             Push Docker image
                                      |
                    Update image tag in k8s/deployment.yaml
                                      |
                               Git commit/push
                                      |
                          Argo CD watches Git path
                                      |
                           Kubernetes deployment
```

## Structure

```text
ecommerce-application/
├── Jenkinsfile
├── Dockerfile
├── pom.xml
├── .gitignore
├── src/main/java/com/example/ecommerce/EcommerceApplication.java
├── src/main/resources/application.properties
└── k8s/
    ├── deployment.yaml
    └── service.yaml
```

## Prerequisites and Jenkins tools

The Jenkins agent needs Java 17, Maven 3.9+, Git, Docker CLI/daemon access and Trivy. Install the Jenkins Pipeline, GitHub and SonarQube Scanner integrations. Use a dedicated secured agent: Docker daemon access is highly privileged.

Configure SonarQube in **Manage Jenkins → System → SonarQube servers** with the server name `sonarqube-server`. Add a SonarQube webhook to `https://YOUR-JENKINS-HOST/sonarqube-webhook/` so the Quality Gate result reaches Jenkins.

## Jenkins credentials

Create these credentials in Jenkins (IDs must match the Jenkinsfile):

| ID | Type | Use |
|---|---|---|
| `dockerhub-creds` | Username with password | Docker Hub login/push |
| `github-write-token` | Username with password | Push updated Kubernetes image tag back to this repo |

For GitHub, use your username and a fine-grained token with Contents: Read and write access to this repository. Never put credentials in source code.

Replace `YOUR_DOCKERHUB_USERNAME` in `Jenkinsfile` and `k8s/deployment.yaml` with your Docker Hub username/repository.

## Create the Jenkins job

1. Push this folder's contents to GitHub, for example repository `ecommerce-application`.
2. Create a Jenkins **Pipeline** job named `ecommerce-application`.
3. Select **Pipeline script from SCM**, SCM **Git**, enter the repo URL, branch `*/main`, Script Path `Jenkinsfile`.
4. Enable **GitHub hook trigger for GITScm polling** and save.

## Two GitHub webhooks — same Jenkins URL

Create a webhook separately in **each** GitHub repository:

| Repository | Jenkins job | Webhook Payload URL |
|---|---|---|
| `ecommerce-infrastructure` | `ecommerce-infrastructure` | `https://YOUR-JENKINS-HOST/github-webhook/` |
| `ecommerce-application` | `ecommerce-application` | `https://YOUR-JENKINS-HOST/github-webhook/` |

For each repo: **Settings → Webhooks → Add webhook**; set the identical Payload URL above, Content type `application/json`, and choose **Just the push event**. Save and inspect Recent Deliveries.

These are two webhook registrations, one per repository, pointing to the same Jenkins endpoint. Jenkins routes the event to the job whose SCM repository matches. Use HTTPS and protect Jenkins; do not expose an unrestricted controller.

## Create Argo CD Application in the UI (no Application YAML)

1. Create the target namespace if it does not exist:
   ```bash
   kubectl create namespace ecommerce
   ```
2. Sign in to the Argo CD UI and click **+ NEW APP**.
3. Application Name: `ecommerce-app`; Project: `default`.
4. Sync Policy: choose **Automatic** if you want Git changes deployed automatically. Enable prune/self-heal only if desired.
5. Repository URL: this GitHub application repository URL.
6. Revision: `main`.
7. Path: `k8s`.
8. Cluster URL: `https://kubernetes.default.svc` for the cluster hosting Argo CD.
9. Namespace: `ecommerce`.
10. Click **Create**.

For a private GitHub repository, first add repository credentials in Argo CD under **Settings → Repositories**. Argo CD periodically polls Git. An optional GitHub webhook to Argo CD can accelerate refresh; it is distinct from the GitHub-to-Jenkins webhook.

## Pipeline stages explained

1. **Checkout:** Jenkins clones the application repository.
2. **Maven:** compiles the Java app, runs tests and packages the JAR.
3. **SonarQube:** analyzes code and waits for the Quality Gate.
4. **Docker:** builds an image containing the Java runtime and JAR.
5. **Trivy:** scans for HIGH and CRITICAL vulnerabilities; a matching finding fails the pipeline.
6. **Docker Hub:** pushes a versioned image tagged with the short Git commit SHA.
7. **Manifest update:** Jenkins changes the image reference in `k8s/deployment.yaml`, commits and pushes it.
8. **Argo CD:** detects the Git change, compares desired state to cluster state and syncs according to the configured policy.
9. **Kubernetes:** rolls out the new pods. Jenkins does not run `kubectl apply`; Argo CD performs deployment.

The pipeline skips commits that modify only `k8s/` so the automated image-tag commit does not cause an endless build loop.

## Verify

Local build:
```bash
mvn clean test package
```

After deployment:
```bash
kubectl -n ecommerce get deployments
kubectl -n ecommerce get pods
kubectl -n ecommerce get services
kubectl -n ecommerce rollout status deployment/ecommerce-app
kubectl -n ecommerce port-forward service/ecommerce-app 8080:80
```
Then open `http://localhost:8080`.

## Production considerations

This is a learning project, not a hardened production setup. Add TLS ingress, secret management, image signing, resource policies, environment promotion, monitoring and tested rollback procedures before production. Tune Trivy policy deliberately. Pin tools and dependencies and protect the `main` branch.
