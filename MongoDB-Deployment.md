MongoDB is a NoSQL database common in many Node.js applications. You can run a MongoDB server locally, on a different server or provider, or using a container technology like Docker. However, since this is all very technical and is prone to many challenges depending on what system you are using, we will be using the free cloud provider set up by MongoDB, called Atlas.

First, sign up for free at https://www.mongodb.com/cloud/atlas/register (preferably using a society account, as opposed to a personal or university account). Give your organization a name, and a project like `Society Elections`. Select "Shared Clusters" so that we can run this for free.

[[image]]

Assuming you're in the UK, you'll want to locate your database in Ireland, as this is the closest region. Leave the cluster tier and additional options at their free defaults, and call your cluster something sensible like `elections-cluster`.

[[image]]

Once your cluster is up and running it will look something like this:

[[image]]

Now we will want to create a database user that can access and control the data programmatically from our application. Click "Connect", and configure the following options:

1. Allow Access from Anywhere
2. Username and Password of your choice, we will create a new user later for security reasons, so call this one something along the lines of `dbAdmin`, and **keep note of the password**
3. Connect your Application
4. Node.js Version 3.6 or later
5. Copy the connection string and keep it somewhere safe alongside your password, this is what the website uses to connect to the database

The next step is to create the collection (or database) that we will use for our application. On the cluster overview page shown previously, select "Collections" on your cluster. There won't be any collections, but that's OK. Select "Add my own data" and give some sensible names, e.g. `elections-database` and `deleteme`. Do not cap the collection. The collection won't actually be needed as the collections we need will be created by the application.

Time to create a new user for our database. On the left-hand side you should see a sidebar, click the "Database Access" button. Now add a new database user, with password authentication. Choose sensible options for the username and password, e.g. `dbElectionsUser` and a strong password (which you should save for later).

Under "Database User Privileges" we want to select "Grant specific privileges". We are going to follow the mindset of "least-privilege", that is granting a user or application only the privileges it needs to do its job. In our case, we want to grant `readWrite` to the `elections-database` database. Leave the collections blank to grant this privilege to all collections in the database. Also restrict access to just our `elections-cluster`.

And that's it :) now that we've created our user and database, we can continue with the deployment knowing we have access to a database.