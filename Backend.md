# Java spring boot and spring framework


## Why spring framework?

Since we need to store data for specific entities (Produkt, Bestellung, Lieferanten ...) in a database, we need an easy tool to structure things for us.
Spring framework transforms every Java class with a table in the database. for example the class:


    @Entity
    class Produkt {
        @Id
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


# Links

* <a href="https://www.postman.com/downloads/">Download Postman</a>
