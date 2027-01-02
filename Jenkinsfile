pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    environment {
        APP_NAME = "crud-rest-api"
        APP_PORT = "8080"
        GITHUB_REPO = "https://github.com"
        GITHUB_STATUS_CONTEXT = "ci/jenkins"
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Mengambil source code dari GitHub'
                checkout scm
            }
        }

        stage('Check Node.js') {
            steps {
                echo 'Memeriksa Node.js dan npm'
                sh '''
                    docker run --rm node:20-alpine sh -c "node --version && npm --version"
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Menginstall dependencies'
                sh '''
                    docker run --rm \
                        -v jenkins-lab_jenkins_home:/var/jenkins_home \
                        -w "$WORKSPACE" \
                        node:20-alpine npm ci
                '''
            }
        }

        stage('Run Tests') {
            steps {
                echo 'Memeriksa sintaks aplikasi'
                sh '''
                    docker run --rm \
                        -v jenkins-lab_jenkins_home:/var/jenkins_home \
                        -w "$WORKSPACE" \
                        node:20-alpine node --check app.js
                '''
            }
        }


        stage('Build and Push Docker Image') {
            steps {
                script {
                    env.IMAGE_TAG = sh(
                        script: 'git rev-parse --short=12 HEAD',
                        returnStdout: true
                    ).trim()
                }

                withCredentials([
                    usernamePassword(
                        credentialsId: 'ghcr-push-token',
                        usernameVariable: 'GHCR_USER',
                        passwordVariable: 'GHCR_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x

                        echo "$GHCR_TOKEN" | docker login ghcr.io \
                            -u "$GHCR_USER" \
                            --password-stdin

                        docker build \
                            -t ghcr.io/gibransyah1/crud-rest-api:$IMAGE_TAG \
                            .

                        docker push \
                            ghcr.io/gibransyah1/crud-rest-api:$IMAGE_TAG

                        docker logout ghcr.io
                    '''
                }
            }
        }

        stage('Deploy') {
            when {
                expression {
                    return sh(
                        script: '''
                            git fetch origin +refs/heads/main:refs/remotes/origin/main
                            test "$(git rev-parse HEAD)" = "$(git rev-parse origin/main)"
                        ''',
                        returnStatus: true
                    ) == 0
                }
            }

            steps {
                echo 'Menyiapkan database dan deployment aplikasi'

                withCredentials([
                    string(
                        credentialsId: 'mysql-root-password',
                        variable: 'DB_ROOT_PASSWORD'
                    )
                ]) {
                    sh '''
                        set +x

                        # Membuat Docker network
                        docker network inspect crud-network >/dev/null 2>&1 || \
                            docker network create crud-network

                        # Membuat volume database permanen
                        docker volume create crud_mysql_data

                        # Menghapus container lama
                        docker rm -f crud-rest-api || true
                        docker rm -f crud-mysql || true

                        # Menjalankan MariaDB
                        docker run -d \
                            --name crud-mysql \
                            --network crud-network \
                            --restart unless-stopped \
                            -e MARIADB_ROOT_PASSWORD="$DB_ROOT_PASSWORD" \
                            -e MARIADB_DATABASE=belajar \
                            -v crud_mysql_data:/var/lib/mysql \
                            mariadb:11.4

                        # Menunggu database siap
                        for i in $(seq 1 60); do
                            if docker exec crud-mysql \
                                mariadb-admin ping -h 127.0.0.1 \
                                -uroot -p"$DB_ROOT_PASSWORD" \
                                --silent >/dev/null 2>&1; then
                                echo "Database siap!"
                                break
                            fi

                            if [ "$i" -eq 60 ]; then
                                echo "Database gagal dijalankan"
                                docker logs crud-mysql
                                exit 1
                            fi

                            sleep 2
                        done

                        # Membuat tabel mahasiswa
                        docker exec crud-mysql \
                            mariadb -uroot -p"$DB_ROOT_PASSWORD" belajar \
                            -e "CREATE TABLE IF NOT EXISTS mahasiswa (
                                id INT AUTO_INCREMENT PRIMARY KEY,
                                nim VARCHAR(30) NOT NULL,
                                nama VARCHAR(100) NOT NULL,
                                email VARCHAR(150),
                                alamat TEXT
                            );"

                        # Menjalankan aplikasi Express
                        docker run -d \
                            --name crud-rest-api \
                            --network crud-network \
                            --restart unless-stopped \
                            -e DB_HOST=crud-mysql \
                            -e DB_PORT=3306 \
                            -e DB_USER=root \
                            -e DB_PASSWORD="$DB_ROOT_PASSWORD" \
                            -e DB_NAME=belajar \
                            -p 8081:8080 \
                            crud-rest-api:latest

                        echo "Deployment selesai!"
                    '''
                }
            }
        }

        stage('Checkout API Automation') {
            steps {
                echo 'Mengambil repository Java API Automation...'

                dir('api-automation') {
                    git branch: 'main',
                        url: 'https://github.com'
                }
            }
        }

        stage('Run API Automation') {
            steps {
                echo 'Menjalankan Java REST Assured Automation...'

                sh '''
                    docker run --rm \
                        --network crud-network \
                        --add-host=host.docker.internal:host-gateway \
                        -v jenkins-lab_jenkins_home:/var/jenkins_home \
                        -w "$WORKSPACE/api-automation" \
                        maven:3.9-eclipse-temurin-17 \
                        mvn -B clean test \
                        -DbaseUrl=http://host.docker.internal:8082
                '''

                sh '''
                    echo "=== CEK HASIL TEST ==="
                    ls -la api-automation/target || true

                    echo "=== CEK FOLDER ALLURE ==="

                    if [ -d api-automation/target/allure-results ]; then
                        ls -la api-automation/target/allure-results
                    else
                        echo "Folder allure-results belum dibuat."
                    fi
                '''
            }
        }

        stage('Deploy to CentOS 8') {
            when {
                branch 'main'
            }

            steps {
                script {
                    sshagent(credentials: ['centos8-production-ssh']) {
                        sh '''
                            set -e

                            ssh -o StrictHostKeyChecking=accept-new \
                                -p 2222 \
                                deployadmin@host.docker.internal \
                                "cd /opt/crud-rest-api && \
                                IMAGE_TAG=$IMAGE_TAG docker compose pull api && \
                                IMAGE_TAG=$IMAGE_TAG docker compose up -d api && \
                                docker compose ps"
                        '''
                    }
                }
            }
        }
    }

    post {

        success {
            echo 'CI/CD BERHASIL!'
        }

        failure {
            echo 'CI/CD GAGAL!'
        }

        always {

            // 1. Menyimpan hasil pengujian Allure
            archiveArtifacts(
                artifacts: 'api-automation/target/allure-results/**',
                allowEmptyArchive: true
            )

            // 2. Membuat Allure Report jika hasil tersedia
            script {
                def allurePath = 'api-automation/target/allure-results'

                def allureCheck = sh(
                    script: """
                        if [ -d '${allurePath}' ] && \
                           [ -n "\$(find '${allurePath}' -type f -print -quit)" ]; then
                            exit 0
                        else
                            exit 1
                        fi
                    """,
                    returnStatus: true
                )

                if (allureCheck == 0) {
                    allure([
                        includeProperties: false,
                        jdk: '',
                        results: [[
                            path: allurePath
                        ]]
                    ])

                    echo 'Allure Report berhasil diproses.'
                } else {
                    echo 'Folder Allure Results kosong atau belum tersedia.'
                }
            }

            // 3. Mengirim status build ke GitHub
            script {
                try {
                    def commitSha = sh(
                        script: 'git rev-parse HEAD',
                        returnStdout: true
                    ).trim()
                    
                    def resultState =
                        currentBuild.currentResult == 'SUCCESS'
                            ? 'SUCCESS'
                            : 'FAILURE'

                    def resultMessage =
                        currentBuild.currentResult == 'SUCCESS'
                            ? 'Jenkins pipeline berhasil'
                            : 'Jenkins pipeline gagal'

                    step([
                        $class: 'GitHubCommitStatusSetter',

                        reposSource: [
                            $class: 'ManuallyEnteredRepositorySource',
                            url: env.GITHUB_REPO
                        ],

                        commitShaSource: [
                            $class: 'ManuallyEnteredShaSource',
                            sha: commitSha
                        ],

                        contextSource: [
                            $class: 'ManuallyEnteredCommitContextSource',
                            context: env.GITHUB_STATUS_CONTEXT
                        ],

                        errorHandlers: [
                            [$class: 'ShallowAnyErrorHandler']
                        ],

                        statusResultSource: [
                            $class: 'ConditionalStatusResultSource',
                            results: [
                                [
                                    $class: 'AnyBuildResult',
                                    message: resultMessage,
                                    state: resultState
                                ]
                            ]
                        ]
                    ])

                    echo "Status GitHub berhasil dikirim: ${resultState}"

                } catch (err) {
                    echo "Gagal mengirim status ke GitHub: ${err}"
                }
            }
        }
    }
}
//check sekali lagi