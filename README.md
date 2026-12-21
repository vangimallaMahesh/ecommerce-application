# E-commerce Application Repository

This is the **application repository**. It contains a Java 17 / Spring Boot application, its Dockerfile, a Jenkins CI/CD pipeline, and Kubernetes manifests. The Jenkins pipeline tests and scans the application, publishes a commit-tagged Docker image, then updates the Kubernetes Deployment YAML in this repository. Argo CD watches that YAML and can synchronize the change to Kubernetes.

![Supplied architecture](../ecommerce-infrastructure/docs/supplied-architecture.png)



The separate `ecommerce-infrastructure` repository uses Terraform to create demo AWS infrastructure. Its Jenkinsfile does not update this application's YAML.

## Application delivery flow

![Application repository push, Jenkins image pipeline, Kubernetes manifest commit, and Argo CD sync](docs/application-delivery.svg)

Jenkins commits the new image tag into `k8s/deployment.yaml`; it does not run `kubectl apply`. Argo CD reads the changed manifest from Git and deploys it according to the Argo CD sync policy configured for this application.

## How pushes select the Jenkins job

The application and infrastructure projects are separate GitHub repositories with separate Jenkins Pipeline jobs:

| GitHub repository receiving the push | Jenkins job | What it handles |
|---|---|---|
| `ecommerce-application` | `ecommerce-application` | Application tests, analysis, image build/scan/push, and Kubernetes image-tag update |
| `ecommerce-infrastructure` | `ecommerce-infrastructure` | Terraform validation/plan and approved AWS infrastructure apply |

Add a push webhook to each GitHub repository. Both can use `https://YOUR-JENKINS-HOST/github-webhook/`, but each Jenkins job must be configured with the matching repository URL under **Pipeline script from SCM** and have **GitHub hook trigger for GITScm polling** enabled. Jenkins matches the webhook event with the job's configured SCM repository. Therefore, a push to the application repository should run its application job, not the infrastructure job, and vice versa.

This selects the job by **repository**, not by file path. Most application-repository pushes run the application pipeline. The Jenkinsfile has one special skip: if the checked-out commit changes only files under `k8s/`, it skips the app build stages. The current detection checks the file list for `HEAD` only; it is not a full diff of every commit in a multi-commit push.

## What the pipeline does

The [`Jenkinsfile`](Jenkinsfile) is declarative. It requires a Linux/Unix Jenkins agent with Java 17, Maven, Git, Docker CLI/daemon access, and Trivy. Configure the SonarQube server name and credentials in Jenkins as described below.

### 1. Checkout and change detection

- `checkout scm` checks out the commit selected by the Jenkins job's SCM configuration.
- `git rev-parse --short=12 HEAD` stores the checked-out commit's first 12 characters in `GIT_SHA`; that value is used as the Docker image tag.
- `git diff-tree --no-commit-id --name-only -r HEAD` lists paths changed by the checked-out commit.
- `SKIP_APP_BUILD` becomes `true` only when there is a non-empty change list and every changed path starts with `k8s/`.
- All build, analysis, Docker, and manifest-update stages use `when` conditions to run only when `SKIP_APP_BUILD` is not `true`. If it is true, **Skip k8s-only commit** prints a message instead.

Because the file list is for `HEAD`, a multi-commit push is classified using its last checked-out commit, not the combined changes across all commits. A normal app source change in that commit causes the full app pipeline to run.

### 2. Maven Test and Package

`mvn -B clean verify` deletes previous Maven build output, compiles the source, runs the configured tests, and verifies/packages the application. A Maven failure stops later stages.

### 3. SonarQube Analysis and Quality Gate

- `withSonarQubeEnv('sonarqube-server')` supplies the Jenkins-configured SonarQube connection.
- `mvn -B sonar:sonar -Dsonar.projectKey=$SONAR_PROJECT_KEY` submits the analysis under the configured `ecommerce-app` project key.
- `waitForQualityGate abortPipeline: true` waits up to 10 minutes for the analysis result. A failed gate aborts the pipeline.
- Configure a SonarQube webhook to `https://YOUR-JENKINS-HOST/sonarqube-webhook/` so SonarQube can send the gate result back to Jenkins.

### 4. Docker Build

`docker build -t ${IMAGE_REPOSITORY}:${GIT_SHA} .` builds the image from the repository's Dockerfile and tags it with the Git SHA. The default repository value is a placeholder and must be replaced with your Docker Hub namespace/repository.

### 5. Trivy Image Scan

`trivy image --severity HIGH,CRITICAL --exit-code 1 ...` scans the just-built image. A HIGH or CRITICAL finding makes Trivy return a failing exit code and stops the pipeline before image publication. Review and deliberately configure vulnerability policy for your environment.

### 6. Docker Hub Push

Jenkins loads the username/password credential with ID `dockerhub-creds`, logs in using `--password-stdin`, pushes the SHA-tagged image, and logs out. The password is not written into the Jenkinsfile. Jenkins masks managed credential values in logs; do not print or commit them.

### 7. Update the Kubernetes image in Git

This is the stage that updates a YAML file:

1. It runs only if the commit is **not** classified as Kubernetes-manifest-only.
2. Jenkins uses the credential `github-write-token` to get a GitHub username and write token.
3. `set -eu` makes the shell stop on command errors and on unset variables.
4. `sed -i "s|image: .*|image: ${IMAGE_REPOSITORY}:${GIT_SHA}|" k8s/deployment.yaml` replaces each matching `image:` line in the checked-out Deployment manifest with the newly built image reference, for example `your-user/ecommerce-app:1a2b3c4d5e6f`.
5. Jenkins sets a commit author, stages only `k8s/deployment.yaml`, and creates a commit message containing the image SHA and `[skip ci]`.
6. If `git commit` returns nonzero, the current script exits this shell block with code 0. This accommodates a no-change commit, but it can also mask another commit error; inspect logs if the manifest did not get pushed.
7. Jenkins reads the configured `origin` URL, removes existing embedded credentials if present, temporarily sets an authenticated HTTPS remote, and pushes the commit to `main`.
8. After a successful push, it restores the original clean URL. If the push fails, `set -e` exits before restoration; the workspace should be discarded or cleaned and the failure investigated. The GitHub token must have permission to write repository contents and `main` must allow the bot's push (or use a repository-approved alternative).

This edits the manifest in the Jenkins workspace and pushes the resulting commit back into the application repository. The tracked file is [`k8s/deployment.yaml`](k8s/deployment.yaml). It does not update the infrastructure repository or `k8s/service.yaml`.

### 8. Avoiding a build loop

The manifest update causes another GitHub push event. On that run, the changed path is under `k8s/`, so `SKIP_APP_BUILD` becomes `true`; build, SonarQube, Docker, and manifest-update stages are skipped. The skip is implemented by the changed-file condition, **not solely by the `[skip ci]` text** in the commit message.

### 9. Post action

`post { always { ... } }` logs Docker out whether the pipeline succeeds or fails. The `|| true` intentionally prevents a logout cleanup failure from changing the build result.

## Kubernetes manifests and Argo CD

`k8s/deployment.yaml` defines two application replicas in the `ecommerce` namespace. Its container image is the field Jenkins changes. The deployment also defines HTTP readiness and liveness probes at `/health` and CPU/memory requests and limits.

`k8s/service.yaml` exposes the selected pods inside the cluster as a `ClusterIP` service on port 80, targeting the container's named HTTP port.

Create the Argo CD Application in the Argo CD UI (there is no Argo CD Application YAML in this repository):

1. Create the Kubernetes namespace if it does not exist: `kubectl create namespace ecommerce`.
2. In Argo CD, select **+ NEW APP** and choose a name such as `ecommerce-app` and project `default`.
3. Set the source repository to this application repository, target revision `main`, and path `k8s`.
4. Set destination cluster to `https://kubernetes.default.svc` for the cluster running Argo CD and namespace to `ecommerce`.
5. Choose the sync policy. Enable automatic sync only if Git changes should deploy without a manual sync; configure prune/self-heal intentionally.
6. For a private repository, add read credentials in Argo CD under **Settings → Repositories**.

When Jenkins pushes the changed Deployment manifest, Argo CD detects the Git change through polling or an optional Argo CD webhook. Argo CD compares the Git desired state with the cluster and syncs according to the selected policy. Jenkins itself does not apply the manifest to Kubernetes.

## Jenkins and credentials setup

### Credentials and integrations

Create these Jenkins credentials with the exact IDs:

| Credential ID | Jenkins credential type | Purpose |
|---|---|---|
| `dockerhub-creds` | Username with password | Authenticate to Docker Hub for image push |
| `github-write-token` | Username with password | Push the updated Deployment manifest to this GitHub repo |

Use a fine-grained GitHub token with only the required repository **Contents: Read and write** permission. Never put tokens or passwords in source control.

Configure SonarQube in **Manage Jenkins → System → SonarQube servers** with the server name `sonarqube-server`. Add the SonarQube webhook to `https://YOUR-JENKINS-HOST/sonarqube-webhook/`.

Replace `YOUR_DOCKERHUB_USERNAME` in the Jenkinsfile and initial `image:` value in `k8s/deployment.yaml` with the correct Docker Hub repository. The configured Docker Hub repository must exist and be accessible to the credential.

### Create the Jenkins job and GitHub webhook

1. Push the contents of this folder to its own GitHub repository, for example `ecommerce-application`.
2. Create a Jenkins **Pipeline** job named `ecommerce-application`.
3. Select **Pipeline script from SCM** → **Git**, enter this repository's URL, set branch to `*/main`, and set **Script Path** to `Jenkinsfile`.
4. Enable **GitHub hook trigger for GITScm polling**.
5. In this GitHub repository, add a webhook at **Settings → Webhooks → Add webhook**. Use payload URL `https://YOUR-JENKINS-HOST/github-webhook/`, content type `application/json`, and **Just the push event**.
6. Ensure Jenkins is reachable over HTTPS and properly secured.

## Repository layout

```text
ecommerce-application/
├── Jenkinsfile
├── Dockerfile
├── pom.xml
├── src/main/java/com/example/ecommerce/EcommerceApplication.java
├── src/main/resources/application.properties
└── k8s/
    ├── deployment.yaml
    └── service.yaml
```

## Run and verify locally

Build and test with Java 17 and Maven:

```bash
mvn -B clean verify
```

After Argo CD syncs the app, check the cluster:

```bash
kubectl -n ecommerce get deployments,pods,services
kubectl -n ecommerce rollout status deployment/ecommerce-app
kubectl -n ecommerce port-forward service/ecommerce-app 8080:80
```

Open `http://localhost:8080`; the application also exposes `/health` for the Kubernetes probes.

## Production considerations

This is a learning project, not a hardened production setup. Docker daemon access on Jenkins agents is highly privileged. Use isolated agents, least-privilege GitHub/Docker/AWS credentials, protected branches, reviewed image-scan policy, pinned dependencies, Kubernetes secrets management, TLS ingress, resource monitoring, and tested rollback procedures before production use.
