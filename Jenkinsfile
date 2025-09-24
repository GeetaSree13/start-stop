@Library('gcp-jenkins-library@1.97.0') _
def containerAgent = libraryResource 'agent.yaml'
pipeline{
    agent{
        kubernetes{
            label 'infra_hub_instance_manager'
            defaultContainer 'jnlp'
            yaml "$containerAgent"
        }
    }
    
    parameters {
        choice(
            name: 'CONFIG_FILE',
            choices: ['variables-simple.yaml', 'variables.yaml'],
            description: 'Configuration file to use'
        )
        booleanParam(
            name: 'DRY_RUN',
            defaultValue: false,
            description: 'Show what would be done without executing'
        )
    }

stages {
        stage("activating SA"){
            steps{
                script{
                  container('gcloud') {
                    withCredentials([file(credentialsId: "gcp-org-infra-hub-serviceaccount", variable: 'SA')]) {
                    sh("gcloud auth activate-service-account --key-file=${SA}")
                    }
                  }
                }
            }
        }
        stage("installing dependencies"){
            steps{
                container("gcloud"){
                    sh("apt-get update --quiet")
                    sh("apt-get install openssh-client")
                    sh("apt-get install git")
                    sh("apt-get install ansible -y")
                    sh("apt-get update && apt-get install dnsutils -y")
                }
            }
        }
        stage("Clone Ansible Repo"){
            environment {
                ACCESS_KEY = credentials('atlantisbottoken')
            }
            steps {
                container("gcloud"){
                    sh("git clone --branch master https://atlantisbot:$ACCESS_KEY@stash.gdn-app.com/scm/da/solr-scaling-ansible.git")
                }
            }
        }
         stage("Parse Configuration"){
            steps{
                script{
                        container('gcloud') {
                        def config = readYaml(file: params.CONFIG_FILE)
                        
                        // Set variables from config
                        env.OPERATION = config.operation
                        env.PROJECT_ID = config.project_id
                        env.ZONE = config.zone
                        env.INSTANCE_NAME = config.instance_name
                        
                        echo "=== Configuration Loaded ==="
                        echo "Operation: ${env.OPERATION}"
                        echo "Project: ${env.PROJECT_ID}"
                        echo "Zone: ${env.ZONE}"
                        echo "Instance: ${env.INSTANCE_NAME}"
                        
                        if (params.DRY_RUN) {
                            echo "=== DRY RUN MODE - No actual changes will be made ==="
                        }
                        
                        // Validate operation
                        if (!env.OPERATION.matches("start|stop")) {
                            error("Invalid operation: ${env.OPERATION}. Must be 'start' or 'stop'")
                        }
                    }
                }
            }
        }
        stage("Validate Instance"){
            steps{
                script{
                    container('gcloud'){
                        echo "=== Validating Instance Exists ==="
                        
                        def instanceExists = sh(
                            script: "gcloud compute instances describe ${env.INSTANCE_NAME} --project ${env.PROJECT_ID} --zone ${env.ZONE} --format='value(name)' 2>/dev/null || echo 'NOT_FOUND'",
                            returnStdout: true
                        ).trim()
                        
                        if (instanceExists == "NOT_FOUND" || instanceExists == "") {
                            error("Instance '${env.INSTANCE_NAME}' not found in project '${env.PROJECT_ID}' zone '${env.ZONE}'")
                        }
                        
                        echo "✅ Instance '${env.INSTANCE_NAME}' found in project '${env.PROJECT_ID}'"
                        
                        // Get current instance status
                        def currentStatus = sh(
                            script: "gcloud compute instances describe ${env.INSTANCE_NAME} --project ${env.PROJECT_ID} --zone ${env.ZONE} --format='value(status)'",
                            returnStdout: true
                        ).trim()
                        
                        echo "Current instance status: ${currentStatus}"
                        env.CURRENT_STATUS = currentStatus
                    }
                }
            }
        }
        stage("Execute Instance Operation"){
            steps{
                script{
                  container('gcloud'){
                        echo "=== Executing ${env.OPERATION.toUpperCase()} operation on ${env.INSTANCE_NAME} ==="
                        
                        if (params.DRY_RUN) {
                            echo "DRY RUN: Would ${env.OPERATION} instance '${env.INSTANCE_NAME}' in project '${env.PROJECT_ID}' zone '${env.ZONE}'"
                            echo "Current Status: ${env.CURRENT_STATUS}"
                            return
                        }
                        
                        if (env.OPERATION == "stop") {
                            if (env.CURRENT_STATUS == "TERMINATED") {
                                echo "⚠️  Instance is already stopped (TERMINATED)"
                            } else {
                                echo "🛑 Stopping instance..."
                                
                                // Create ansible hosts file for the instance
                                def fullHostname = "${env.INSTANCE_NAME}"
                                sh("echo '[all]\n${fullHostname}' > hosts")
                                
                                // Optional: Try to stop services gracefully using ansible (if reachable)
                                try {
                                    withCredentials([sshUserPrivateKey(credentialsId: "rocky-ansible-private-key", keyFileVariable: 'ANSIBLE_KEY'),file(credentialsId: "ansible-vault-password", variable: 'ANSIBLE_VAULT')]) {
                                        echo "Attempting graceful service shutdown via Ansible..."
                                        sh("""export ANSIBLE_HOST_KEY_CHECKING=False && timeout 60 ansible-playbook --vault-password-file=\$ANSIBLE_VAULT --private-key=\$ANSIBLE_KEY -i hosts solr-scaling-ansible/tasks/solr-stop.yml -u ansible | tee /tmp/execution.log || echo "Ansible failed or timed out, proceeding with instance stop" """)
                                    }
                                } catch (Exception e) {
                                    echo "Ansible graceful shutdown failed: ${e.getMessage()}, proceeding with instance stop"
                                }
                                
                                // Stop the GCP instance
                                def result = sh(
                                    script: "gcloud compute instances stop ${env.INSTANCE_NAME} --project ${env.PROJECT_ID} --zone ${env.ZONE}",
                                    returnStatus: true
                                )
                                
                                if (result == 0) {
                                    echo "✅ Instance '${env.INSTANCE_NAME}' stopped successfully"
                                } else {
                                    error("❌ Failed to stop instance '${env.INSTANCE_NAME}'")
                                }
                            }
                        } else if (env.OPERATION == "start") {
                            if (env.CURRENT_STATUS == "RUNNING") {
                                echo "⚠️  Instance is already running"
                            } else {
                                echo "▶️  Starting instance..."
                                
                                // Start the GCP instance
                                def result = sh(
                                    script: "gcloud compute instances start ${env.INSTANCE_NAME} --project ${env.PROJECT_ID} --zone ${env.ZONE}",
                                    returnStatus: true
                                )
                                
                                if (result == 0) {
                                    echo "✅ Instance '${env.INSTANCE_NAME}' started successfully"
                                    echo "⏳ Waiting 60 seconds for instance to fully boot..."
                                    sh("sleep 60")
                                    
                                    // Optional: Start services using ansible (if configured)
                                    try {
                                        def fullHostname = "${env.INSTANCE_NAME}"
                                        sh("echo '[all]\n${fullHostname}' > hosts")
                                        
                                        withCredentials([sshUserPrivateKey(credentialsId: "rocky-ansible-private-key", keyFileVariable: 'ANSIBLE_KEY'),file(credentialsId: "ansible-vault-password", variable: 'ANSIBLE_VAULT')]) {
                                            echo "Starting services via Ansible..."
                                            sh("""export ANSIBLE_HOST_KEY_CHECKING=False && timeout 120 ansible-playbook --vault-password-file=\$ANSIBLE_VAULT --private-key=\$ANSIBLE_KEY -i hosts solr-scaling-ansible/tasks/solr-start.yml -u ansible | tee /tmp/execution.log || echo "Ansible service start failed or timed out" """)
                                            sh(script:'set +x; if grep -iq "failed:\\|error\\|fatal" /tmp/execution.log; then echo "⚠️  Ansible service start had errors, but instance is running"; else echo "✅ Services started successfully"; fi')
                                        }
                                    } catch (Exception e) {
                                        echo "Service startup via Ansible failed: ${e.getMessage()}, but instance is running"
                                    }
                                } else {
                                    error("❌ Failed to start instance '${env.INSTANCE_NAME}'")
                                }
                            }
                        }
                        
                        // Final status check
                        def finalStatus = sh(
                            script: "gcloud compute instances describe ${env.INSTANCE_NAME} --project ${env.PROJECT_ID} --zone ${env.ZONE} --format='value(status)'",
                            returnStdout: true
                        ).trim()
                        
                        echo "=== Operation Complete ==="
                        echo "Final instance status: ${finalStatus}"
                  }
                }
            }
        }
        
    }
}


