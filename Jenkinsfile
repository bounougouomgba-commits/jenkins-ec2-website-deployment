pipeline {
    agent any

    stages {
        stage('Deploy Website on Jenkins EC2') {
            steps {
                sh '''
                sudo apt update
                sudo apt install -y apache2
                sudo systemctl start apache2
                sudo systemctl enable apache2
                sudo rm -rf /var/www/html/*
                sudo cp website/index.html /var/www/html/index.html
                sudo systemctl restart apache2
                '''
            }
        }
    }
}