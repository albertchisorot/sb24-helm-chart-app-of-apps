pipeline {
    agent any
    
    environment {
        registry = 'image-registry.standardbank.co.ao'
        repository = 'helm/app-of-apps'
        REGISTRY_AUTH = credentials('LOCAL_REGISTRY_CREDENTIALS')
    }
    
    stages {


        stage('Pre Build') {
            steps {
                sh 'echo Logging in to Registry...'
                sh '/usr/local/bin/helm registry login $registry -u $REGISTRY_AUTH_USR -p $REGISTRY_AUTH_PSW' // Replace <username> and <password> with actual values or use Jenkins credentials
                sh 'echo Compare current helm chart build version and existing helm versions'
                script {
                    def chartPath = pwd()
                    echo "Chart Path: $chartPath"
                    def version = sh (script: "grep 'version:' $chartPath/Chart.yaml", returnStdout: true).trim()
                    echo "Version: $version"
                    def (_, value) = version.tokenize(':')
                    value = value.trim()
                    echo "Cleaned Version: $value"
                    sh 'chmod +x ./compare_tags.sh'
                    sh "./compare_tags.sh $registry $repository $value"
                }
            }
        }

        stage('Build') {
            steps {
                sh 'echo Packaging the Helm chart...'
                sh 'mkdir /chart-destination'
                script {
                    def chartPath = pwd()
                    sh "/usr/local/bin/helm package $chartPath --destination /chart-destination"
                    chartPackage = sh (script: "find /chart-destination -name '*.tgz'", returnStdout: true).trim()
                    echo "Chart Package: $chartPackage"
                    env.CHART_PACKAGE = chartPackage // Store the chart package path in an environment variable for later use
                }
            }
        }

        stage('Post Build') {
            steps {
                sh 'echo Pushing the packaged Helm chart to Registry...'
                script {
                    def chartPackage = env.CHART_PACKAGE
                    sh "echo $chartPackage"
                    sh "/usr/local/bin/helm push $chartPackage oci://$registry"
                }
            }
        }
    }
}