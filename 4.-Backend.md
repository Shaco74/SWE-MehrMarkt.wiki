# Java spring framework


## Why spring framework?

Since we need to store data for specific entities (Produkt, Bestellung, Lieferanten ...) in a database, we need an easy tool to structure things for us.
Spring framework transforms every Java class with a table in the database. for example the class:


    @Entity
    class Produkt {
        @Id
        @GeneratedValue(strategy = GenerationType.IDENTITY)
        private int id;
        
        private string name; 

        ...

    }



 creates a table in the database with its attributes as columns.


Now, we need to operate on these tables using CRUD operations (Create, read, update and delete) Example : create new product, get all products etc..
This can be done easily using JPA Repositories

    @Repository
    public interface ProductRepository extends JpaRepository<Product, Integer> {}

JpaRepository has build-in methods like _.save()_ _.findAll()_ which will return/writes objects in the database, depending on the entity.


## How to interact with the front end?

As we've learned, Websites needs to maintain HTTP Requests (GET, POST, PUT ...).

The Frontend will send such requests to the Backend, the Backend should respond accordingly, and send objects back to the Frontend.

For example:

When the user clicks on Lieferanten, The Frontend should send a GET Request to the Backend. The Request will be sent to a specific path, let's say https://MehrMarkt.de/Lieferant/all

Spring Controller will recieve this request, and will use JpaRepository to send back all the Lieferanten.

The spring controller looks like this:

    @RestController
    @RequestMapping("/Lieferant") // here we specify the path for the entity Lieferant
    public class LieferantController {

        @Autowired
        private LieferantRepository lieferantRepository; // we link the Repository

        @GetMapping("/all") // here we specify the path for getting all the Lieferanten
        public List<Lieferant> getAllLieferanten(){
            return lieferantRepository.findAll(); // we return all the Lieferanten

        }


The Front end will then receive a JSON object (JavaScript Object Notation) that contains all the data.

    [
        {
            "id": 1,
            "name": "Lieferando",
            "products": []
        },
        {
            "id": 2,
            "name": "ToGo!",
            "products": []
        }
    ]

I used Postman to send this HTTP Request, This is a screenshot of what was actually happening:

<img width="643" alt="image" src="https://user-images.githubusercontent.com/34665497/197364217-612fecbe-cb35-465d-bee5-6baabc58dc2c.png">


# Running Java Spring


## setting up your Database

1. Please download <a href="https://www.apachefriends.org/download.html">XAMPP</a>.

XAMPP is a program that runs phpMyAdmin (GUI for the database) along with a php Server

2. open XAMPP Control Panel, and start Apache & MySQL

<img width="499" alt="image" src="https://user-images.githubusercontent.com/34665497/197367331-bdf68d8f-d2e1-4689-9226-f7154c7726c7.png">


3. click on Admin, which is on the right of MySQL. You will be redirected to phpMyAdmin database homepage.

4. Create a new database, with the name _**test-mehrmarkt**_

<img width="182" alt="image" src="https://user-images.githubusercontent.com/34665497/197367373-9952b06d-f53f-4558-b188-3890744daff8.png">


## running application

1. Clone the project if you haven't yet. see <a href="https://github.com/Shaco74/SWE-MehrMarkt/wiki/Git---Clone-the-project!">Git Clone the project!</a>

2. Now, open the Backend Folder separately using Intellij. _File / Open_

3. You will see a pop-up window that asks your permission to install Maven dependencies. click on install.

4. if you missed it, find the file pom.xml under mehrmarktsystem. _Right-click / Maven / Generate Sources and Update Folders_

5. open the file at _src/main/java/com/mehrmarkt/mehrmarktsystem/MehrmarktsystemApplication.java_. you will be able to run it:

<img width="674" alt="image" src="https://user-images.githubusercontent.com/34665497/197367524-5da01ef6-3ae0-4078-8a57-cd6e0f687650.png">


Your application is successful, if the terminal shows the following:

<img width="546" alt="image" src="https://user-images.githubusercontent.com/34665497/197367572-09aa6dff-9c72-44d7-98b9-466ee28feeac.png">    


and if you go back to phpMyAdmin and opened the database test-mehrmarkt, you will find tables automatically generated:

<img width="176" alt="image" src="https://user-images.githubusercontent.com/34665497/197367649-d56aecaa-0990-4f1b-96b5-9a44a06a0cb4.png">


# Links

* <a target="_blank" href="https://www.postman.com/downloads/">Download Postman</a>

* <a target="_blank" href="https://youtu.be/YVl6M5ztOu8">Spring basics (Video)</a>
