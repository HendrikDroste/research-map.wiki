# Introduction

To provide components in the frontend with the necessary data, a connection to the mongodb needs to be established. This is done via the mongodb.ts file.

# mongodb.ts

### Purpose of component

The component is not visible to the end user. Its purpose is just to establish the necessary database connection.

### Technical explination

- The component uses the MongoClient component directly from mongo db to connect to the respective database. Further information can be obtained from the following article: [https://www.mongodb.com/developer/languages/javascript/nextjs-with-mongodb/](https://www.mongodb.com/developer/languages/javascript/nextjs-with-mongodb/)
- The database is identified through its uri that is saved in a local enviroment and then loaded into a constant
    
    ```jsx
    const uri = process.env.NEXT_PUBLIC_MONGODB_URI
    ```
    
- Then the client is connected via the clientPromise
    
    ```jsx
    	if (process.env.NODE_ENV === 'development') {
      // In development mode, use a global variable so that the value
      // is preserved across module reloads caused by HMR (Hot Module Replacement).
      if (!global._mongoClientPromise) {
        client = new MongoClient(uri, options)
        global._mongoClientPromise = client.connect()
      }
      clientPromise = global._mongoClientPromise
    } else {
      // In production mode, it's best to not use a global variable.
      client = new MongoClient(uri, options)
      clientPromise = client.connect()
    }
    ```
    
- At the end of the component the clientPromise gets exported. By this if a database connection is needed (e.g., for an API Route) the clientPromise can be imported from the mongodb.ts component
    
    ```jsx
    // Export a module-scoped MongoClient promise. By doing this in a
    // separate module, the client can be shared across functions.
    export default clientPromise
    ```