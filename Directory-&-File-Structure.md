### Basic Overview
```
/public 
/src
  /assets -> Images, Icons, Videos, Logos
  /components -> Reusable UI Components
  /data -> Contains static or mock data used across components/pages
  /pages -> Route based pages
  /utils -> Reusable logic based functions 
  App.jsx -> Root Component, contains NavBar, and all page routes 
  main.jsx -> Entry point
  index.css -> Global Styling
staticwebapp.config.json
swa-cli.config.json
vite.config.js
```

### Configs 
* Vite Config (vite.confg.jsx) 
  * Configuration for vite (default settings) 
* SWA Config (staticwebapp.config.json)
  * Azure static web app configuration file 
  * Contains routes **
* SWA cli config (swa-cli.config.json)
  * Config file for the Azure SWA CLI, defines environment settings for local development and deployment
  * `outputLocation` is a line of interest