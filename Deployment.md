# Local
1. Install maven. 
2. Clone the (https://github.com/bohdanMm/RubberDuck) project by typing git clone https://github.com/bohdanMm/RubberDuck
3. Build the JAR file using Maven by typing mvn clean package
4. When the web app has been created, start it by typing mvn spring-boot:run
5. Test it locally by either visiting http://localhost:8080/api/enum/training-rates.
# Azure
1. Create resource group RubberDuck.
2. Create Azure Database for PostgreSQL server inside created group.
3. Create database inside created database.
4. Add created database properties to project properties.
5. Create App Service with java 17 as environment inside created group.
6. Go to created App Service Deployment Center and add new Deployment for project.
7. Wait while deployment is completing.
8. Check server availability via link https://rubberduckweb.azurewebsites.net/api/enum/genders. 
Result of deployment:
<img width="550" alt="image" src="https://user-images.githubusercontent.com/37384001/208770771-6b0b16b0-797b-45c1-bbaa-fe75b58a64c9.png">

 
