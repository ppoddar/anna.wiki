# Project Organization

The directory hierarchy of the project are shown below
```
.
├── admin-manager                      The part of the application that requires administrative role
│   └── public
│       └── admin
├── bin                                utility shell functions 
├── config                             configuration 
├── data                               data about food items and pre-defined users
│   ├── menu
│   └── users
├── database                           database schema and setup scripts
├── doc
├── order-manager                      order management application
│   ├── public                         the client files shown in browser or mobile
│   │   ├── css
│   │   ├── html
│   │   ├── images
│   │   └── scripts
│   ├── security
│   └── sql                           SQL used by the application
├── src                               Server side JavaScript source
├── test                              Test
│   ├── data
│   └── specs
└── webdriverio-test
    └── test
        └── specs
```
