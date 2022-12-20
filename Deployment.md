# Model

<img width="751" alt="image" src="https://user-images.githubusercontent.com/37384001/208779572-2f6e3822-e3a0-4656-b1fb-119c41c9b523.png">

* Web service with HTML pages is an Azure App Service were is deployed HTML pages.
* PostgreSQL is data base deployed via Azure Database for PostgreSQL server.
* Web server is Spring application deployed via App Service. It uses Java 17 and requires connection to DB.
* Monitoring and alerting is used for gathering information about server and display issues.
* Azure Blob Storage is used for storing user and dish pictures.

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

Setting of deployment:

<img width="467" alt="image" src="https://user-images.githubusercontent.com/37384001/208770976-be28ffee-5642-4daf-97dc-0145305e670b.png">

Result of build and deploy:

<img width="756" alt="image" src="https://user-images.githubusercontent.com/37384001/208771018-a69b8745-f18e-4b55-b586-29d5c03b5fd2.png">


 
