pipeline {
    agent any

    stages {
    /*
        stage('build') {
            agent{
                docker{
                    image 'node:18-alpine'
                    reuseNode true
                }
            }
            steps {
                sh '''
                    ls -lah
                    node --version
                    npm --version
                    npm ci   #used instead of npm install
                    npm run build
                    ls -lah
                '''
            }
        }
     */  
        stage('test') {
            agent {
                docker {
                    image 'node:18-alpine'
                    reuseNode true
                }
            }
            steps {
                sh '''
                    echo 'Test stage'
                    #test -f ./build/index.html
                    echo 'Running the test now'
                    npm test
                '''
            }
        }
        stage('E2E') {
            agent {
                docker {
                    image 'mcr.microsoft.com/playwright:v1.66.0-noble'
                    alwaysPull false
                    reuseNode true
                }
            }
            steps {
                sh '''
                    npm install serve
                    npm audit fix --force
                    server -s build &
                    sleep 10
                    npx playwright test
                '''
            }
        }
    }

    post {
        always {
            junit 'test-results/junit.xml'
        }
    }
}
