### Installation

    Visit official for update version.

    $ sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
    $ echo 'deb http://downloads-distro.mongodb.org/repo/ubuntu-upstart dist 10gen' | sudo tee       /etc/apt/sources.list.d/mongodb.list
    $ sudo apt-get update
    $ sudo apt-get install -y mongodb-org


### Starting Mongo DB 
    
    $ sudo mongod --smallfiles  

### Common Administration Commands

    $ sudo service mongod start
    $ sudo service mongod stop
    $ sudo service mongod restart

### Log File Location 
    
    /var/log/mongodb/mongod.log    
    

### Loading a Data

    $ mongo 127.0.0.1/your_database data.js 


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

### Advance Queries

    // Operators
    db.links.find({ favourites : { $gt: 50 }, {title: 1, favourites: 1 , _id: 0} });
    db.links.find({ favourites : { $gt: 100 , $lt: 300 }, {title: 1, favourites: 1 , _id: 0} });

    // In Array ( $in ) and Not In Array ( $nin)
    db.links.find({ 'name.first' : { $in : ['John' , 'Jane' ]}, { 'name.first' : 1})

    // All - needs to satisfy all conditions 
    db.links.find({ 'name.first' : { $all : ['John' , 'Jane' ]}, { 'name.first' : 1})

    // Not Equal
    db.links.find({ tags : { $ne : 'code'}, { 'title' : 1, tags: 1});

    // Or And Nor
    db.users.find({ $or: [{'name.first' : 'John'}, {'name.last' : 'Doe' }] }, { name: 1});

    // Exist - means find all users that has emails values
    db.users.find( {email: { $exist: true} } , { name: 1, _id: 0});

    // Mod and Not
    db.links.find( { favourites: { $not: $mod: [5,0] }}} . {title: 1, favourites: 1, _id: 0});
    
    // ElementMatch
    db.links.find({ logins: { $elemMatch: { at: { $lt: new Date(2012,3,30)} } } }, { name: 1, logins:1} )
    

### Making Where More Complex

    // Where
    db.users.find( {$where: 'this.name.first === "John"'} )

    db.users.find( {$where: 'this.name.first === "John"'} , age: 30 ) 

    var f = function(){ return this.name.first === "John" };
    db.user.find(f);

    db.users.find( { $where: f });    

### Distinct
   
    db.links.distinct('url');
    db.links.distinct('favourites');

### Group

    db.links.group({ 
        key: { userId: true },
        initial: { favCount: 0 },
        reduce: function (doc, o) { o.favCount += doc.favourites }, 
        finalize: function(o) { o.name = db.users.findOne({ _id: o.userId}).name; }} ) }
    })


### Regular Expression
    
    db.links.find( {title: /test\+$/ } , {title: 1});   
    db.links.find( {title: { $regex: /test\+$/ } }, {title: 1} );   
    db.links.find( {title: { $regex: /test\+$/ , $ne: "sample" } }, {title: 1} );   

### Count

    db.users.find({ 'name.first' : "John"}).count();
    db.users.count({ 'name.first' : "John"});


### Ordering (1) Ascending (-1) Descending

    db.blinks.find( {} , { title: 1, _id: 0}).sort( { title: 1 });
    db.blinks.find( {} , { title: 1, favourites: 1, _id: 0}).sort( {favourites: -1 , title: 1});

### Limit N Documents

    db.blinks.find( {} , { title: 1, favourites: 1, _id: 0}).sort( {favourites: -}).limit(10);


### Pagination Example

    // Page 1
    db.links.find({}, {title: 1, _id: 0}).skip(0 * 3).limit(3);
   
    // Page 2
    db.links.find({}, {title: 1, _id: 0}).skip(1 * 3).limit(3);

### Updating Documents
 
    // 1st parameter = Condition
    // 2nd parameter = Change its job to developer 
    db.users.update({'name.first' : 'John'} , { job: 'developer'})

    // Upsert - Update first if nothing found Do an Insert
    db.users.update({'name.first' : 'John'} , { job: 'developer'} , true)

    // Update to increment value. This increment by 5.
    var n = { title : "test book" }
    db.links.update( n, { $inc : { favourites: 5 } });

    // Update a document
    var q = { name: "Harold Kim" }
    db.users.update( q, { $set : { job : "web developer" } } );
   
    // Unset a field 
    var q = { name: "Harold Kim" }
    db.users.update( q, { $unset : { job: "Web Developer" } } );

    // Updating multiple documents
    // 3rd parameter = false - we are not doing upserts
    // 4th parameter = true - we are updating multiple fields
    db.users.update( { name : 'Jane' }, { $set : { job: "developer" } , false, true }


### Saving (Another way)

    var o = db.users.findOne( { name: "Kim" } );
    o.job = "Web Developer";
    db.users.save(o);

### Find And Modify
    
    // new : true -- is to display the modified document
    db.users.findAndModify({
        query: { name: "Kate Wills" }
        update: { $set : { age: 20 } }
        new: true
    });
   
    db.links.findAndModify({
        query: { favourites: 110 }
        update: { $inc : { favourites: 10 }, 
        sort: { title: 1 },
        new: true, 
        fields: { title: 1, favourites: 1, _id: 0 } 
    })
    

### Push (Push to an object)

    var n = { title: "Sample" };
    db.links.update(n, { $push: { tags: 'blog' } } );

    // Push all values
    db.links.update(n, { $pushAll: { tags: ['one','two', 'three'] }} );

    // Adding items to an array.
    db.links.update(n, { $addToSet: { tags: { $each: ['one', 'four'] } } });

### Pull (Removing an object)

    // Remove one item
    db.link.update(n, { $pull: { tags : 'four'} });
   
    // Remove multiple items
    db.link.update(n, { $pullAll: { tags : ['two' , 'three'] } });


### Pop

    var n = { title: "Sample" };
   
    // Pop at the end
    db.links.pop(n, { $pop : { tags: -1 }); 

    // Pop array at the beginning
    db.links.pop(n, { $pop : { tags: 1 }); 

### Rename All Fields

    db.user.update( { field_old: true} , { $rename ; { 'field_old' : 'new_field'} } , false, true);

### Deleting

    db.users.remove({ name: 'Kim' });

    db.users.findAndModify({
       query: { 'name.first' : /Kim/ },
       remove: true
    });

    // Deleting collection
    db.users.drop();
   
    // Deleting database
    db.dropDatabase();

### Indexing

    db.links.find( {title: "Test"}).explain();
    db.system.indexes.find();

    // 1 - as ascending
    db.links.ensureIndex({title:1 });

    // Deletes all duplicates base on unique title
    db.links.ensureIndex({title:1 } , unique: true, dropsDups: true);

    // Means only index that has a "Title" field
    db.links.ensureIndex({title:1 } , sparse: true);

    // Compound Indexes
    db.links.ensureIndex({title: 1 , url: 1})

    // Delete an Index
    db.system.indexes.find();
    db.links.dropIndex( "title_1_url_1");
    

### PHP

    $m = new Mongo();
    $db = $m->Projec;
    $user = $db->users;

    $user->insert( array(
         "name" => "Kim" 
      )
    );

    foreach( $user->find() AS $u ){
        $id   = $u["_id"];
        $name = $u["name"];
    }

    // Retrieving by Id
    $user = $user->findOne( array( "_id" => new  MongoId( $_GET['id'])) );
    print_r($user);


    // Update
    $user->update(
       array( '_id' => new MongoID( $_GET['id'),  
       array(
           "name" => "Test Name", 
           "job"  => "Web Developer"
       )
    );
   
    // Delete
    $user->remove( array( "_id" => new MongoID( $_GET['id'] ));


### NodeJS + Express Framework
 
    mongo = require("mongodb");
    
    db = new mongo.Db("myapp", new mongo.Server('localhost', 27017));
    users = db.collection("users");

    app.get("/", function( req, res) {
        users.find().toArray( function(err, docs) {
            if(err) throw err;
            res.render("index.jade", {people: docs} );
        });
    });


    app.get("/update/:id", function( req, res) {
       users.findOne( _id : new mongo.ObjectID( req.params.id), function( err, doc){
          if(err) throw err;
          res.render("update.jade", {people: docs} );
      }}); 
    });



    
    
    


