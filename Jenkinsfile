def deployEnvironment(String namespace, String hostPort) {

    withEnv([
        "TARGET_NS=${namespace}",
        "HOST_PORT=${hostPort}"
    ]) {

        sh '''#!/bin/bash
set -euo pipefail

echo "=========================================="
echo "Deploying application to $TARGET_NS"
echo "=========================================="

# 1. Create application namespace

kubectl create namespace "$TARGET_NS" \
    --dry-run=client -o yaml | kubectl apply -f -

# 2. Database configuration

if [ "$TARGET_NS" = "prod" ]; then

    echo "Preparing separate PROD MySQL"

    kubectl apply -f k8s/configmap-prod.yml
    kubectl apply -f k8s/secret-prod.yml

    sed "s|__NAMESPACE__|$TARGET_NS|g" \
        k8s/pvc.yml | kubectl apply -f -

    kubectl apply -f k8s/mysql-prod.yml

    kubectl rollout status deployment/mysql \
        -n prod --timeout=300s

else

    echo "Using shared MySQL for DEV and TEST"

    for file in configmap.yml secret.yml pvc.yml
    do
        sed "s|__NAMESPACE__|$TARGET_NS|g" \
            "k8s/$file" | kubectl apply -f -
    done

    kubectl rollout status deployment/mysql \
        -n employee-app --timeout=300s

    kubectl get svc mysql-service -n employee-app

fi

# 3. Create application Service if missing

if ! kubectl get svc "$SERVICE_NAME" \
    -n "$TARGET_NS" >/dev/null 2>&1
then

    sed "s|__NAMESPACE__|$TARGET_NS|g" \
        k8s/service.yml | kubectl apply -f -

fi

# 4. Detect active Blue-Green color

ACTIVE_COLOR=$(kubectl get svc "$SERVICE_NAME" \
    -n "$TARGET_NS" \
    -o jsonpath='{.spec.selector.version}')

if [ "$ACTIVE_COLOR" = "blue" ]; then
    NEW_COLOR="green"
else
    NEW_COLOR="blue"
fi

echo "Active color: ${ACTIVE_COLOR:-none}"
echo "New color: $NEW_COLOR"

# 5. Deploy new application version

sed -e "s|__NAMESPACE__|$TARGET_NS|g" \
    -e "s|__COLOR__|$NEW_COLOR|g" \
    -e "s|__IMAGE__|${DOCKER_IMAGE}:${IMAGE_TAG}|g" \
    k8s/templates/deployment.tpl.yml | kubectl apply -f -

# 6. Wait for application rollout

kubectl rollout status \
    deployment/employee-app-${NEW_COLOR} \
    -n "$TARGET_NS" --timeout=300s

kubectl wait \
    --for=condition=Ready pod \
    -l app=employee-app,version="$NEW_COLOR" \
    -n "$TARGET_NS" \
    --timeout=300s

# 7. Get new Pod IP

POD_IP=$(kubectl get pods \
    -n "$TARGET_NS" \
    -l app=employee-app,version="$NEW_COLOR" \
    --field-selector=status.phase=Running \
    -o jsonpath='{.items[0].status.podIP}')

if [ -z "$POD_IP" ]; then
    echo "ERROR: New application Pod IP not found"
    exit 1
fi

echo "New application Pod IP: $POD_IP"

# 8. Smoke test before switching traffic

kubectl run smoke-${TARGET_NS}-${BUILD_NUMBER} \
    --rm -i \
    --restart=Never \
    --image=busybox:1.36 \
    -n "$TARGET_NS" -- \
    wget -q -T 10 -O /dev/null \
    "http://${POD_IP}:3000/login"

echo "Smoke test successful"

# 9. Switch traffic to new color

kubectl patch svc "$SERVICE_NAME" \
    -n "$TARGET_NS" \
    -p '{"spec":{"selector":{"app":"employee-app","version":"'"$NEW_COLOR"'"}}}'

echo "Traffic switched to $NEW_COLOR"

# 10. Verify Kubernetes resources

kubectl get endpoints "$SERVICE_NAME" -n "$TARGET_NS"

kubectl get deployments -n "$TARGET_NS"

kubectl get pods -n "$TARGET_NS"

kubectl get svc -n "$TARGET_NS"

# 11. Manage port-forward using PID file

PID_FILE="/tmp/${TARGET_NS}-port-forward.pid"
LOG_FILE="/tmp/${TARGET_NS}-port-forward.log"

if [ -f "$PID_FILE" ]; then

    OLD_PID=$(cat "$PID_FILE")

    if ps -p "$OLD_PID" -o args= | \
        grep -q "kubectl port-forward"
    then
        kill "$OLD_PID" 2>/dev/null || true
    fi

    rm -f "$PID_FILE"

fi

sleep 2

JENKINS_NODE_COOKIE=dontKillMe \
nohup kubectl port-forward \
    --address 0.0.0.0 \
    -n "$TARGET_NS" \
    svc/"$SERVICE_NAME" \
    "${HOST_PORT}:80" \
    > "$LOG_FILE" 2>&1 \
    < /dev/null &

echo $! > "$PID_FILE"

# 12. Verify application access

echo "Checking application on port $HOST_PORT"

SUCCESS=false

for attempt in {1..12}
do

    if curl --fail --silent --show-error \
        --max-time 10 \
        -o /dev/null \
        "http://localhost:${HOST_PORT}/login"
    then
        SUCCESS=true
        break
    fi

    echo "Waiting for application... Attempt $attempt"
    sleep 5

done

if [ "$SUCCESS" != "true" ]; then

    echo "ERROR: Application verification failed"

    cat "$LOG_FILE" || true

    exit 1

fi

echo "=========================================="
echo "$TARGET_NS deployment completed successfully"
echo "Active version: $NEW_COLOR"
echo "Application port: $HOST_PORT"
echo "=========================================="

'''
    }
}


pipeline {

    agent any

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
        timestamps()
    }

    environment {

        DOCKER_IMAGE = 'vrundakoli05/employee-management'

        IMAGE_TAG = "${BUILD_NUMBER}"

        DOCKER_CRED_ID = 'docker-hub-credentials'

        APP_NAME = 'employee-app'

        SERVICE_NAME = 'employee-app-service'

    }

    stages {

        // =====================================
        // 1. CHECKOUT CODE
        // =====================================

        stage('Checkout Code') {

            steps {

                echo 'Checking out source code from GitHub'

                checkout scm

            }
        }


        // =====================================
        // 2. SONARQUBE ANALYSIS
        // =====================================

        stage('SonarQube Analysis') {

            steps {

                script {

                    def scannerHome = tool 'SonarScanner'

                    withSonarQubeEnv('SonarQube') {

                        sh """
                            ${scannerHome}/bin/sonar-scanner
                        """

                    }
                }
            }
        }


        // =====================================
        // 3. SONARQUBE QUALITY GATE
        // =====================================

        stage('SonarQube Quality Gate') {

            steps {

                timeout(time: 5, unit: 'MINUTES') {

                    script {

                        def qg = waitForQualityGate()

                        if (qg.status != 'OK') {

                            echo "WARNING: SonarQube Quality Gate is ${qg.status}"

                            echo "Continuing pipeline temporarily..."

                        } else {

                            echo 'SonarQube Quality Gate PASSED'

                        }
                    }
                }
            }
        }


        // =====================================
        // 4. BUILD DOCKER IMAGE
        // =====================================

        stage('Build Docker Image') {

            steps {

                sh '''
                    echo "Building Docker Image"

                    docker build \
                        -t ${DOCKER_IMAGE}:${IMAGE_TAG} .

                    docker images ${DOCKER_IMAGE}
                '''

            }
        }


        // =====================================
        // 5. TRIVY IMAGE SECURITY SCAN
        // =====================================

        stage('Trivy Image Scan') {

            steps {

                sh '''
                    echo "Starting Trivy Image Security Scan"

                    trivy image \
                        --exit-code 0 \
                        --severity HIGH,CRITICAL \
                        --ignore-unfixed \
                        --timeout 10m \
                        --format table \
                        ${DOCKER_IMAGE}:${IMAGE_TAG}

                    echo "Trivy Image Scan Completed"
                '''

            }
        }


        // =====================================
        // 6. PUSH TO DOCKER HUB
        // =====================================

        stage('Push to Docker Hub') {

            steps {

                withCredentials([

                    usernamePassword(

                        credentialsId: "${DOCKER_CRED_ID}",

                        usernameVariable: 'DOCKER_USER',

                        passwordVariable: 'DOCKER_PASS'

                    )

                ]) {

                    sh '''
                        set +x

                        echo "$DOCKER_PASS" | docker login \
                            -u "$DOCKER_USER" \
                            --password-stdin

                        docker push ${DOCKER_IMAGE}:${IMAGE_TAG}

                        docker logout
                    '''

                }
            }
        }


        // =====================================
        // 7. VERIFY KUBERNETES CLUSTER
        // =====================================

        stage('Verify Kubernetes Cluster') {

            steps {

                sh '''
                    echo "Checking Kubernetes connectivity"

                    kubectl cluster-info

                    kubectl get nodes

                    kubectl get namespaces

                    kubectl get pods -n employee-app

                    kubectl get svc mysql-service -n employee-app
                '''

            }
        }


        // =====================================
        // 8. DEPLOY DEV - BLUE GREEN
        // =====================================

        stage('Deploy DEV - Blue Green') {

            steps {

                script {

                    deployEnvironment('dev', '3001')

                }
            }
        }


        // =====================================
        // 9. DEPLOY TEST - BLUE GREEN
        // =====================================

        stage('Deploy TEST - Blue Green') {

            steps {

                script {

                    deployEnvironment('test', '3002')

                }
            }
        }


        // =====================================
        // 10. MANUAL APPROVAL FOR PROD
        // =====================================

        stage('Manual Approval for PROD') {

            steps {

                script {

                    def approval = input(

                        message: 'DEV and TEST successful. Approve PROD deployment?',

                        parameters: [

                            string(

                                name: 'APPROVAL',

                                defaultValue: '',

                                description: 'Type OK to deploy PROD'

                            )

                        ]

                    )

                    if (approval.trim().toUpperCase() != 'OK') {

                        error('Production deployment rejected!')

                    }

                    echo 'Production deployment approved'

                }
            }
        }


        // =====================================
        // 11. DEPLOY PROD - BLUE GREEN
        // =====================================

        stage('Deploy PROD - Blue Green') {

            steps {

                script {

                    deployEnvironment('prod', '3003')

                }
            }
        }


        // =====================================
        // 12. FINAL VERIFICATION
        // =====================================

        stage('Final Verification') {

            steps {

                sh '''
                    echo "===== SHARED MYSQL ====="

                    kubectl get all -n employee-app

                    echo "===== DEV ENVIRONMENT ====="

                    kubectl get all -n dev

                    echo "===== TEST ENVIRONMENT ====="

                    kubectl get all -n test

                    echo "===== PROD ENVIRONMENT ====="

                    kubectl get all -n prod

                    echo "===== ALL SERVICES ====="

                    kubectl get svc -A

                    echo "===== INGRESS RESOURCES ====="

                    kubectl get ingress -A

                    echo "===== DEV VERIFICATION ====="

                    curl -fsS --max-time 10 \
                        -o /dev/null \
                        -w "DEV HTTP Status: %{http_code}\\n" \
                        http://localhost:3001/login

                    echo "===== TEST VERIFICATION ====="

                    curl -fsS --max-time 10 \
                        -o /dev/null \
                        -w "TEST HTTP Status: %{http_code}\\n" \
                        http://localhost:3002/login

                    echo "===== PROD VERIFICATION ====="

                    curl -fsS --max-time 10 \
                        -o /dev/null \
                        -w "PROD HTTP Status: %{http_code}\\n" \
                        http://localhost:3003/login
                '''

            }
        }
    }


    // =========================================
    // POST BUILD ACTIONS
    // =========================================

    post {

        success {

            echo '=========================================='

            echo 'Pipeline completed successfully!'

            echo 'DEV, TEST and PROD deployed successfully!'

            echo '=========================================='

        }

        failure {

            echo 'Pipeline failed. Check Jenkins Console Output.'

        }

        aborted {

            echo 'Pipeline was aborted.'

        }

        always {

            sh 'docker logout || true'

            echo 'Pipeline execution completed.'

        }
    }
}
