The project consists of a Spring Boot application that will start a ready-to-go Tomcat server with endpoints defined by the Open Banking API. It uses Hibernate to be able to talk to a MySQL server that holds the resource data (user account info etc). I've chosen not to use the Spring Security module because I wanted to learn how to implement something like that myself, and I figured it might have been easier since I would need to add a lot of Open Banking specific stuff to the OAuth2 protocol. 

### OAuth2

Usually OAuth2 is done by having a separate authentication and resource server. Whenever the resource server receives a request, it will make an API call to the authentication server to see if the access token is valid or not. When this call comes back positive, the resource server returns the requested resource. 

In this project however, I've chosen to keep it on the same server, but the API call is done internally during runtime. Essentially, the AuthenticationManager interface makes up for the 'authentication server'. This is achieved by using 'aspects', all protected endpoints are required to have a correct annotation. Whenever an API call is made to an protected endpoint, the AuthenticationManager swoops in and checks if everything is correct before allowing the endpoint controller to do its own work. 

### Controllers

There are several controllers, each protected in it's own way by different annotations. For example, when a Third Party Provider (TPP) wants to get a 'Bearer' access token, it sends a POST request to `/token/access-token`, which is annotated by `@TPPBasicAuthenticated`, which in turn gets intercepted by the AuthenticationManager, checking the TPP client credentials before allowing the request to continue.  


### Data persistence

The resources are held in a MySQL 5.7.19 Community server. `Users` with a one-to-one relationship to an `Account`, which holds relevant information like transactions and beneficiaries (it's just transactions for now though -13/11/2017). 