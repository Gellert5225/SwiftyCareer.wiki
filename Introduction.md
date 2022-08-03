# Installation

## Prerequisite

- NodeJS (16.16.0)
- MongoDB Community Edition
- Kubernetes
- Docker
- Terraform
- KVM 

## Database

### Development Database

By default, we use our own MongoDB Community Edition hosted in-house. 

This is the recommended method as you cannot push any database changes to the git repository.

### Local Database

You can also start your own local database to experiment new ideas.

<aside class="notice">
Note: you need to create a database user before you access it.
</aside>

> To create a database user, in your Mongo shell, enter: 

```shell
db.createUser({
    user: 'new_username',
    pwd: 'new_password',
    roles: [
        { role: 'userAdminAnyDatabase', db: 'admin' }
    ]
})
```

- Create a directory to your local database:

`mkdir ~/your/db/path`

- After you have installed MongoDB Community version, run 

`mongod --port 27017 --dbpath your/db/path`

- Then you can either run `mongo` in a shell window to browse the database or download MongoDB Compass. More detail can be found [here](https://docs.mongodb.com/manual/administration/install-community/)

- Then create a database admin to authenticate yourself: (refer to the code on the right)

- Stop the mongo instance and restart with `--auth`:

`mongod --port 27017 --auth --dbpath your/db/path`

- Now authenticate yourself towards the `admin` database:

`use admin`

`db.auth("new_username", "new_password")`

<aside class="warning">
Warning: you need to manually update the development database if you want your local changes to work on the development branch.
</aside>

## Server

Our development server runs on bare metal cloud, using Kubernetes. By default, Terraform will create 3 virtual machines, one of them is master node, and two are worker nodes. 

<aside class="warning">
You must have at least a 4 core CPU, and a 6GB RAM. 
</aside>

To run the development server, go to `k8s/terraform/` folder, and run: 

`terraform init`

`terraform plan`

`terraform apply`

This process will take a while, after that, 3 VMs will be created with the following IP addresses:

Name           | IP 
-------------- | ---------
master         | 192.168.122.11
worker-1       | 192.168.122.22
worker-2       | 192.168.122.33

Now, ssh into the master node: 

`ssh swiftycareer@192.168.122.11`

Sweet, now you can join the 2 worker nodes to the k8s cluster, and use the deployment YAML files to deploy the microservices.

# Development

## Mobile

### iOS

Currently only support iPhone. iPad version will be implemented in the future. 

SwiftUI is fairly new and buggy so we decide to use UIKit and Swift in our client code.

## Web

### Front-end

We use EJS as our view engine, you can find more about EJS [here](http://ejs.co). 

All ejs files should be placed insede `views` folder, for javascript, css and images please put them in `public/asset` folder.

### Back-end

We use Node.js and MongoDB as our server + database service. 

All REST routes js files should be placed inside `routes` folder.
