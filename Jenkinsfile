
pipeline {

    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
        buildDiscarder(logRotator(
            numToKeepStr: '10'
        ))
        timeout(time: 30, unit: 'MINUTES')
    }

    environment {
        PROJECT_NAME = 'thesis_agent_project'
        COMPOSE_FILE = 'docker-compose.yml'
        DOCKER_BUILDKIT = '1'
        COMPOSE_DOCKER_CLI_BUILD = '1'
    }

    triggers {
        pollSCM('H/5 * * * *')
    }

    stages {

        // ==================================
        // 1. 실행 환경 확인
        // ==================================
        stage('Environment Check') {
            steps {
                echo '===== 실행 환경 확인 ====='

                sh 'git --version'
                sh 'docker --version'
                sh 'docker compose version'
                sh 'docker info'
            }
        }

        // ==================================
        // 2. GitHub 소스코드 다운로드
        // ==================================
        stage('Checkout') {
            steps {
                echo '===== GitHub 소스코드 다운로드 ====='

                checkout scm

                sh 'git log -1 --oneline'
                sh 'ls -al'
            }
        }

        // ==================================
        // 3. 환경 설정 파일 준비
        // ==================================
        stage('Prepare Environment') {
            steps {
                echo '===== 환경 설정 파일 준비 ====='

                withCredentials([
                    file(
                        credentialsId: 'thesis-agent-env',
                        variable: 'ENV_FILE'
                    )
                ]) {
                    sh '''
                        set +x
                        cp "$ENV_FILE" .env
                        chmod 600 .env
                    '''
                }
            }
        }

        // ==================================
        // 4. Docker Compose 설정 검증
        // ==================================
        stage('Validate') {
            steps {
                echo '===== Docker Compose 설정 검증 ====='

                sh '''
                    docker compose \
                        -p "$PROJECT_NAME" \
                        -f "$COMPOSE_FILE" \
                        config --quiet
                '''
            }
        }

        // ==================================
        // 5. Docker 이미지 빌드
        // ==================================
        stage('Build') {
            steps {
                echo '===== Docker 이미지 빌드 ====='

                sh '''
                    docker compose \
                        -p "$PROJECT_NAME" \
                        -f "$COMPOSE_FILE" \
                        build
                '''
            }
        }

        // ==================================
        // 6. Docker 컨테이너 배포
        // ==================================
        stage('Deploy') {
            steps {
                echo '===== Docker 컨테이너 배포 ====='

                sh '''
                    docker compose \
                        -p "$PROJECT_NAME" \
                        -f "$COMPOSE_FILE" \
                        up -d --no-build --wait --wait-timeout 180
                '''
            }
        }

        // ==================================
        // 7. 배포 결과 확인
        // ==================================
        stage('Verify') {
            steps {
                echo '===== 배포 결과 확인 ====='

                sh '''
                    docker compose \
                        -p "$PROJECT_NAME" \
                        -f "$COMPOSE_FILE" \
                        ps
                '''
            }
        }
    }

    post {

        success {
            echo '================================'
            echo 'CI/CD BUILD SUCCESS'
            echo '프로젝트 배포 완료'
            echo '================================'
        }

        failure {
            echo '================================'
            echo 'CI/CD BUILD FAILURE'
            echo '================================'

            sh '''
                if [ -f "$COMPOSE_FILE" ] && [ -f .env ]; then
                    docker compose \
                        -p "$PROJECT_NAME" \
                        -f "$COMPOSE_FILE" \
                        logs --tail=100 || true
                fi
            '''
        }

        always {
            sh 'rm -f .env'
            echo '===== Pipeline 종료 ====='
        }
    }
}
