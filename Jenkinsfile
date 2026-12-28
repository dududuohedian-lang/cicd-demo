pipeline {
    agent any

    environment {
        APP_NAME = "my-web-app"
    }

    stages {
        stage('1. 拉取代码') {
            steps {
                checkout scm
            }
        }

        stage('2. 构建 Docker 镜像') {
            steps {
                sh 'docker build -t ${APP_NAME}:${BUILD_NUMBER} .'
            }
        }

        stage('3. 部署上线') {
            steps {
                sh '''
                    docker rm -f ${APP_NAME} || true
                    docker run -d --name ${APP_NAME} -p 8081:80 --restart=always ${APP_NAME}:${BUILD_NUMBER}
                    docker image prune -f
                '''
            }
        }
    }
}
