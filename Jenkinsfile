node {
    stage('Build') {
        echo 'Building Java Application...'
        git branch: 'main',
            url: 'https://github.com/Ksai-24/bob.git'
        sh 'javac hello.java'
        echo 'Build Completed Successfully'
    }

    stage('Test') {
        echo 'Testing Java Application...'
        sh 'java hello'
    }

    stage('Deploy') {
        echo 'Deployment stage completed'
    }
}
