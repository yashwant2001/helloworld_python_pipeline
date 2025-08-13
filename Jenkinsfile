 pipeline { 
     agent any 
  
     stages { 
         stage('Clone Repo') { 
             steps {
                 git branch: 'main', url: 'https://github.com/yashwant2001/helloworld_python_pipeline.git' 
             } 
         } 
  
         stage('Run Script') { 
             steps { 
                 sh 'python3 helloworld.py' 
             } 
         } 
     } 
 }
