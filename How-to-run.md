# Steps:

* Start the service of MySQL Server, then make sure that this DB **bank_xyz** is up and running
  - ```
    spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
    spring.datasource.driverClassName=com.mysql.jdbc.Driver
    spring.datasource.url=jdbc:mysql://localhost:3306/bank_xyz
    spring.datasource.username=root
    spring.datasource.password=root
    ```

* Run the APP using the below commands: 
  - ```
    cd ex01_restful_web-service
    mvn clean package
    java -jar target\ex01_restful_web-service-1.0.jar
    ```

***

![502558194-60dd27a2-f735-43ed-90c5-36ae8c525dc6](https://github.com/user-attachments/assets/99fc02b3-abd2-4dac-b4d2-82b9a7ae08be)
