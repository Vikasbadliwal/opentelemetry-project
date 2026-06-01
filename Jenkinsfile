@Library('otel-library') _

pipeline {

    agent any

    stages {

        stage('Read Config') {

            steps {

                script {

                    def props = readProperties(
                        file: 'config/deployment.properties'
                    )

                    otelDeploy(

                        repoUrl: scm.userRemoteConfigs[0].url,

                        branch: env.BRANCH_NAME,

                        environment:
                            props.ENVIRONMENT,

                        slackChannel:
                            props.SLACK_CHANNEL_NAME,

                        actionMessage:
                            props.ACTION_MESSAGE,

                        keepApprovalStage:
                            props.KEEP_APPROVAL_STAGE,

                        playbook:
                            'ansible/deploy.yml'
                    )
                }
            }
        }
    }
}
