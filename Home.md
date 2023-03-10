Welcome to the Model-Scripted-pipeline wiki!

node{
   stage("SCM Checkout'){
     git 'https://github.com/damodaranj/my-app.git'
    }