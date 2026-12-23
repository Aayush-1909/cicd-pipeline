

pipeline{
      agent any
        
      stages{
            stage('checkout source code'){
                steps{
                   echo('pulling code from git repo')
                   checkout scm
                }
            }
            stage('build & excute script'){
                steps{
                    echo('running first.py')
                    bat('python first.py')
               }
            }
            stage('code stability check'){
                steps{
                    echo('verifying pipeline excution')
                    echo("python script excuted successfully")
                   }
                }
            }
        post{
            sucess{
                echo('SUCESS: CI pipeline completed successfully')
            }
            failure{
                echo('FAILURE: pipleline failed.check build logs')
            }
        }
}
