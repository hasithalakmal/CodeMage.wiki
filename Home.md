# Installation Guide
* Download project from [https://github.com/hasithalakmal/CodeMage/](https://github.com/hasithalakmal/CodeMage/)
* start your MySQL database server
* Import cm.sql file into MySQL database
* Go to codemageAPI/src/main/resources/ change application.properties
* Go to codemageAPI project folder and run `mvn clean install` or Open project in your IDE and clean build project by IDE
* Then deploy war file in Apache tomcat server
* Go to codemageUI folder through cmd
* run `npm install`
* run `bower install`
* run `gulp serve`
* then type localhost:9000 in your browser (recommended google chrome) and press enter
* Enjoy your application


