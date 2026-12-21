pipeline {
    agent any
    options { timestamps(); disableConcurrentBuilds() }
    environment {
        IMAGE_REPOSITORY = 'YOUR_DOCKERHUB_USERNAME/ecommerce-app'
        SONAR_PROJECT_KEY = 'ecommerce-app'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.GIT_SHA = sh(script: 'git rev-parse --short=12 HEAD', returnStdout: true).trim()
                    env.CHANGED_FILES = sh(script: 'git diff-tree --no-commit-id --name-only -r HEAD', returnStdout: true).trim()
                    env.SKIP_APP_BUILD = (env.CHANGED_FILES && env.CHANGED_FILES.readLines().every { it.startsWith('k8s/') }) ? 'true' : 'false'
                }
            }
        }
        stage('Maven Test and Package') {
            when { expression { env.SKIP_APP_BUILD != 'true' } }
            steps { sh 'mvn -B clean verify' }
        }
        stage('SonarQube Analysis') {
            when { expression { env.SKIP_APP_BUILD != 'true' } }
            steps {
                withSonarQubeEnv('sonarqube-server') {
                    sh 'mvn -B sonar:sonar -Dsonar.projectKey=$SONAR_PROJECT_KEY'
                }
            }
        }
        stage('Quality Gate') {
            when { expression { env.SKIP_APP_BUILD != 'true' } }
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
        stage('Docker Build') {
            when { expression { env.SKIP_APP_BUILD != 'true' } }
            steps { sh 'docker build -t ${IMAGE_REPOSITORY}:${GIT_SHA} .' }
        }
        stage('Trivy Image Scan') {
            when { expression { env.SKIP_APP_BUILD != 'true' } }
            steps { sh 'trivy image --severity HIGH,CRITICAL --exit-code 1 ${IMAGE_REPOSITORY}:${GIT_SHA}' }
        }
        stage('Docker Hub Push') {
            when { expression { env.SKIP_APP_BUILD != 'true' } }
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASSWORD')]) {
                    sh '''
                        set +x
                        echo "$DOCKER_PASSWORD" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push "$IMAGE_REPOSITORY:$GIT_SHA"
                        docker logout
                    '''
                }
            }
        }
        stage('Update Kubernetes Image in Git') {
            when { expression { env.SKIP_APP_BUILD != 'true' } }
            steps {
                withCredentials([usernamePassword(credentialsId: 'github-write-token', usernameVariable: 'GIT_USER', passwordVariable: 'GIT_TOKEN')]) {
                    sh '''
                        set -eu
                        sed -i "s|image: .*|image: ${IMAGE_REPOSITORY}:${GIT_SHA}|" k8s/deployment.yaml
                        git config user.name "jenkins"
                        git config user.email "jenkins@users.noreply.github.com"
                        git add k8s/deployment.yaml
                        git commit -m "Deploy image ${GIT_SHA} [skip ci]" || exit 0
                        REPO_URL=$(git config --get remote.origin.url)
                        CLEAN_URL=$(echo "$REPO_URL" | sed -E 's#https://[^@]+@#https://#')
                        HOST_PATH=${CLEAN_URL#https://}
                        git remote set-url origin "https://${GIT_USER}:${GIT_TOKEN}@${HOST_PATH}"
                        git push origin HEAD:main
                        git remote set-url origin "$CLEAN_URL"
                    '''
                }
            }
        }
        stage('Skip k8s-only commit') {
            when { expression { env.SKIP_APP_BUILD == 'true' } }
            steps { echo 'Only k8s/ changed; skipping build to avoid a webhook loop.' }
        }
    }
    post {
        always { sh 'docker logout >/dev/null 2>&1 || true' }
    }
}
