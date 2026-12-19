pipeline {
        agent any
        stages {
                stage("Fetch code") {
                        steps {
                                git branch: 'main', url:'https://github.com/cdacclass0/project2.git'
                        }
                }
                stage("Build Docker Image") {
                        steps {
                                sh 'docker build -t cdacclass7/project2:${BUILD_NUMBER} .'

                        }
                }
                stage("Login to Docker hub") {
                        steps{
                                script {
                                        withCredentials([usernamePassword(credentialsId: 'docker_cred', passwordVariable:'Abcdefgh7', usernameVariable: 'cdaclass7')]) {
                                                sh 'echo "${Abcdefgh7}" | docker login -u "cdacclass7" --password-stdin'
                                        }
                                }
                        }
                }
                stage("Push image to Docker hub") {
                        steps {
                                sh 'docker push cdacclass7/project2:${BUILD_NUBMER}'
                        }
                }
                stage("Update image to minikube") {
                        steps{
                                sh 'kubectl set image deployment proj2 project2=cdacclass7/project2'
                        }
                }

        }
}

