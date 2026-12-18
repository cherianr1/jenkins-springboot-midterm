pipeline {

    agent any

    tools {
        maven 'Maven-HW7'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Fat JAR') {
            steps {
                sh 'mvn -B clean package'
            }
        }

        stage('Verify Fat JAR') {
            steps {
                sh '''
                ls -lh target/*.jar
                jar tf target/jenkins-springboot-midterm-*.jar | grep 'BOOT-INF/'
                '''
            }
        }

        stage('Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar',
                    fingerprint: true
            }
        }

        stage('Upload JAR to Nexus') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'nexus-credentials',
                        usernameVariable: 'NEXUS_USER',
                        passwordVariable: 'NEXUS_PASS'
                    )
                ]) {
                    sh '''
                    cat > nexus-settings.xml <<EOF
<settings>
    <servers>
        <server>
            <id>nexus</id>
            <username>${NEXUS_USER}</username>
            <password>${NEXUS_PASS}</password>
        </server>
    </servers>
</settings>
EOF

                    mvn -B -s nexus-settings.xml deploy:deploy-file \
                      -DgroupId=com.midterm \
                      -DartifactId=jenkins-springboot-midterm \
                      -Dversion=0.0.1-SNAPSHOT \
                      -Dpackaging=jar \
                      -Dfile=target/jenkins-springboot-midterm-0.0.1-SNAPSHOT.jar \
                      -DrepositoryId=nexus \
                      -Durl=http://nexus:8081/repository/maven-snapshots/ \
                      -DgeneratePom=true

                    rm -f nexus-settings.xml
                    '''
                }
            }
        }
    }
}
