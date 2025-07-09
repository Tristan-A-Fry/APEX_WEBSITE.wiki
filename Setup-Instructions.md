Local Development Setup:
* Prerequisites: Node.js 22.9.0, package manager, SWA cli
* Installation steps:
`npm install`
`npm install -g @azure/static-web-apps-cli`

```> `npm run dev`\```
```> `Build for Production:`\```
```> `npm run build`\```
```> `swa build `\```
```> `swa deploy --env=production --deployment-token={INSERT TOKEN}`\```

Deployment Process:
* Code is deployed to Azure using azure static webapps 
* “--environment-production” deploys to the production environment. This can be changed to a “dev” branch before production if needed
* Note that the “dev” branch would need to be created first in Azure
* Credentials will be shared privately or found in Azure portal
