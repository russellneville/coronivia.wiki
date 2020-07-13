## APP Engine Config 
The Coronivia project uses Google's app engine for hosting. See [App Engine Node Quickstart
](https://cloud.google.com/appengine/docs/standard/nodejs/quickstart) and [Google App Engine Node Docs](https://cloud.google.com/appengine/docs/standard/nodejs) to configure your app engine environment. 

Coronivia.com has been configured to support a beta site and a production site. The deployment destination is governed by setting the service target parameter in the app.yaml file. The default service is the production instance.  Changing the service parameter to `beta` causes the code to be deployed to a separate service.  This could be any arbitrary name desired such as `test`, `dev`, `alpha`, etc.

In `client/src/components/config.js` there is a flag `IS_BETA` which governs to which backend server the client will connect. In development, the client will connect to localhost, port 5000. In production, the code checks if IS_BETA is true and if so uses the beta server URI, otherwise it uses the production URI 

The three parameters in config.js for URIs are: 
* PROD_SERVER_URI: "https://coronivia.com",
* BETA_SERVER_URI: "https://beta-dot-coronivia-280216.wm.r.appspot.com/",
* DEV_SERVER_URI: "http://localhost:5000"

App engine also requires a routing configuration to instruct where to route the beta.cornivia.com requests for the managed security context. This is accomplished through a dispatch.yaml file which has the following config:
```dispatch:
  - url: "beta.coronivia.com/*"
    service: beta
```

In the App Engine console -> Settings -> Custom domains, coronivia.com and beta.coronivia.com were added with the following resulting configuration:
![](https://raw.githubusercontent.com/coolcoastcat/coronivia/master/docs/app-engine-custom-domains.png)

## DNS Config
The domain is currently hosted on Google Domains and the Custom resource records configuration is configured as follows:
![](https://github.com/coolcoastcat/coronivia/blob/master/docs/dns-config.png)
