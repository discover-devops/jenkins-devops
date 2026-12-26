```groovy
node {

    stage('Checkout') {
        echo 'Checking out source code from GitHub'

        git branch: 'master',
            url: 'https://github.com/Rahulmennon007/jenkins-devops.git'
    }

    stage('Build') {
        echo 'Building Java application'

        sh 'mvn clean compile'
    }

    stage('Test') {
        echo 'Executing test cases'

        sh 'mvn test'
    }

    stage('Package') {
        echo 'Packaging application'

        sh 'mvn package -DskipTests'
    }

    stage('Archive') {
        echo 'Archiving WAR file'

        archiveArtifacts artifacts: 'target/*.war',
                         fingerprint: true
    }

    stage('Success') {
        echo 'Jenkins pipeline executed successfully!'
    }
}
```
