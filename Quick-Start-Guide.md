# Quick Start Guide
First, grab RelMongo dependency into your pom or build.gradle : 
```xml
   <dependency>
      <groupId>io.github.kaiso.relmongo</groupId>
      <artifactId>relmongo</artifactId>
      <version>x.y.z</version>
   </dependency>
  ```
See compatibility matrix for versions to use.<br><br>
RelMongo is very simple to use.<br>
given two concepts with "one to *" relation<br><br>

      __________________                         __________________
     |    Person        |                       |    Car           |
     |__________________| 1                  *  |__________________|
     |  name (string)   |---------------------->|   ....           |
     |  cars (list )    |                       |                  |
     |                  |                       |                  |
     |__________________|                       |__________________|

on your Person mongo entity simply add the following annotations from RelMongo :
```
    @OneToMany(fetch=FetchType.EAGER)
    @JoinProperty(name="cars")
    private List<Car> cars;
```
and on your Spring App config class simply add @EnableRelationalMongo annotation:
``` 
    ... Other Annotations
    @EnableRelationalMongo
    public Class AppConfig
    
```
test your code :
``` 
        Car car = new Car();
        car.setColor(Color.BLUE);
        String manufacturer = "BMW";
        car.setManufacturer(manufacturer);
        carRepository.save(car);
        Person person = new Person();
        person.setName("person");
        person.setEmail("person@mail.com");
        person.setCars(Arrays.asList(new Car[] {car}));
        repository.save(person);
        Optional<Person> retreivedPerson = repository.findById(person.getId().toString());
        assertFalse(retreivedPerson.get().getCars().isEmpty());
        assertTrue(retreivedPerson.get().getCars().get(0).getColor().equals(Color.BLUE));
        
```

database layout when executing this test :
- cars collection :
```javascript 
{
    _id : ObjectId(5afaff0e2557db3a140d0f85),
    manufacturer : BMW,
    color : BLUE
}
``` 
- persons collection
```javascript 
  {
    _id : ObjectId(5afaff0e2557db3a140d0f86),
    name : person,
    email : person@mail.com,
    cars : [ 
        {
            _id : ObjectId(5afaff0e2557db3a140d0f85)
            _relmongo_target: cars
        }
    ]
}
``` 