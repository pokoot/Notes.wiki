### Installation

    $ sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
    $ sudo echo 'deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen' | sudo tee /etc/apt/sources.list.d/mongodb.list
    $ sudo apt-get update
    $ sudo apt-get install mongodb-org

### Starting Mongo DB 
    
    $ sudo mongod --smallfiles  

### Common Administration Commands

    $ sudo service mongod start
    $ sudo service mongod stop
    $ sudo service mongod restart

### Log File Location 
    
    /var/log/mongodb/mongod.log    
    

### Loading a Data

    $ mongo 127.0.0.1/users data.js 


### Common Queries Command 

    db.users.find();
    db.users.find().forEach(printjson);
    db.users.find({ email : "pokoot@gmail.com" });
    db.users.findOne({ email: "pokoot@gmail.com"}).name;
    db.users.findOne({ 'name.first' : 'Kim'});

    db.links.find({tags : 'tutorials'}).forEach(printjson);

    // Find with specific fields
    db.links.find({favourites: 100}, {title: 1, url: 1, _id: 0 });
    db.users.findOne({ 'name.first' : 'Kim'} , { 'name.last' : 1});

    // Exclude specific fields
    db.links.find({favourites: 100}, {title: 0});


   


   


    



    

 
    





