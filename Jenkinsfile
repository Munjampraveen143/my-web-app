pipeline {
    agent any

    stages {

        stage('Check Out') {
            steps {
               git branch: 'main', url: 'https://github.com/Munjampraveen143/my-web-app.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building application'
                sh 'mvn clean package'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
                sh 'mvn test'
            }
        }

stage('Upload to Nexus') {
    steps {
        withCredentials([
            usernamePassword(
                credentialsId: 'nexus-creds',
                usernameVariable: 'NEXUS_USER',
                passwordVariable: 'NEXUS_PASS'
            )
        ]) {
            sh '''
                set +x
                umask 077

                cat > nexus-settings.xml <<EOF
<settings>
  <servers>
    <server>
      <id>nexus-releases</id>
      <username>${NEXUS_USER}</username>
      <password>${NEXUS_PASS}</password>
    </server>
  </servers>
</settings>
EOF

                trap 'rm -f nexus-settings.xml' EXIT

                mvn -s nexus-settings.xml deploy:deploy-file \
                  -DgroupId=devops \
                  -DartifactId=cloud \
                  -Dversion=4.5 \
                  -Dpackaging=war \
                  -Dfile=target/cloud-4.5.war \
                  -DrepositoryId=nexus-releases \
                  -Durl=http://18.61.229.136:8081/repository/maven-releases/ \
                  -DgeneratePom=true
            '''
        }
    }
}
stage('Deploy to Tomcat') {
    steps {
        deploy adapters: [
            tomcat9(
                alternativeDeploymentContext: '',
                credentialsId: 'tomcat-cred',
                path: '',
                url: 'http://40.192.2.14:8080'
            )
        ],
        contextPath: '/cloud',
        war: 'target/cloud-4.5.war'
    }
}
    }
}
            

