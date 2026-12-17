node {
    def appDir = '/var/www/nextjs-app'

    stage('Clean Workspace') {
        echo 'Cleaning Jenkins Workspace'
        deleteDir()
    }

    stage('Clone Repo') {
        echo 'Cloning the repository'

        git(
            branch: 'main',
            url: 'https://github.com/Shubham-4181/CICD-Jenkins-AWS.git'
        )
    }

    stage('Deploy Application') {
        echo 'Deploying application'

        sh """
            mkdir -p ${appDir}

            rsync -av --delete \
            --exclude='.git' \
            --exclude='node_modules' \
            ./ ${appDir}/

            cd ${appDir}

            npm install
            npm run build
        """
    }
}