pipeline {
    agent any

    environment {
        // ── Apni values yahan change karein ──
        APP_NAME        = "zomato-clone"
        WAR_FILE        = "zomato-clone.war"
        TOMCAT_URL      = "http://localhost:8080"
        TOMCAT_USER     = credentials('tomcat-credentials')   // Jenkins credential ID
        SONAR_TOKEN     = credentials('sonar-token')          // Jenkins credential ID
        SONAR_HOST      = "http://localhost:9000"
        TRIVY_REPORT    = "trivy-report.html"
    }

    tools {
        maven 'Maven-3.9'      // Jenkins > Global Tool Configuration mein naam set karein
        jdk   'JDK-11'         // Jenkins > Global Tool Configuration mein naam set karein
    }

    stages {

        // ── Stage 1: Code Git se lao ──
        stage('Git Checkout') {
            steps {
                echo '📥 Git se code le rahe hain...'
                git branch: 'main',
                    url: 'https://github.com/YOUR_USERNAME/zomato-clone.git'
                    // credentialsId: 'git-credentials'  // Private repo ke liye uncomment karein
            }
        }

        // ── Stage 2: Maven se WAR build karo ──
        stage('Maven Build') {
            steps {
                echo '🔨 Maven se WAR build ho raha hai...'
                sh 'mvn clean package -DskipTests'
            }
            post {
                success {
                    echo '✅ WAR file successfully bana: target/zomato-clone.war'
                    archiveArtifacts artifacts: 'target/*.war', fingerprint: true
                }
            }
        }

        // ── Stage 3: Trivy security scan ──
        stage('Trivy Security Scan') {
            steps {
                echo '🔍 Trivy se security scan chal raha hai...'
                sh """
                    trivy fs \
                        --format template \
                        --template "@/usr/local/share/trivy/templates/html.tpl" \
                        --output ${TRIVY_REPORT} \
                        --severity HIGH,CRITICAL \
                        .
                """
            }
            post {
                always {
                    publishHTML(target: [
                        allowMissing         : true,
                        alwaysLinkToLastBuild: true,
                        keepAll              : true,
                        reportDir            : '.',
                        reportFiles          : "${TRIVY_REPORT}",
                        reportName           : 'Trivy Security Report'
                    ])
                }
            }
        }

        // ── Stage 4: SonarQube Code Quality Analysis ──
        stage('SonarQube Analysis') {
            steps {
                echo '📊 SonarQube analysis chal raha hai...'
                withSonarQubeEnv('SonarQube') {   // Jenkins > Configure System mein SonarQube naam set karein
                    sh """
                        mvn sonar:sonar \
                            -Dsonar.projectKey=${APP_NAME} \
                            -Dsonar.projectName='Zomato Clone' \
                            -Dsonar.host.url=${SONAR_HOST} \
                            -Dsonar.token=${SONAR_TOKEN}
                    """
                }
            }
        }

        // ── Stage 5: SonarQube Quality Gate check ──
        stage('Quality Gate') {
            steps {
                echo '🚦 Quality Gate check ho raha hai...'
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        // ── Stage 6: Tomcat par Deploy ──
        stage('Deploy to Tomcat') {
            steps {
                echo '🚀 Tomcat par deploy ho raha hai...'
                deploy adapters: [
                    tomcat9(
                        credentialsId : 'tomcat-credentials',
                        path          : "/${APP_NAME}",
                        url           : "${TOMCAT_URL}"
                    )
                ],
                contextPath: "${APP_NAME}",
                war: "target/${WAR_FILE}"
            }
        }
    }

    // ── Pipeline ke baad notification ──
    post {
        success {
            echo "✅ Pipeline successful! App deploy ho gayi: ${TOMCAT_URL}/${APP_NAME}"
        }
        failure {
            echo '❌ Pipeline fail ho gayi. Logs check karein.'
        }
        always {
            cleanWs()  // Workspace clean karo
        }
    }
}
