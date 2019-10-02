JSON Web Token (JWT) allows for the secure transmission information as a JSON object. These objects are signed with a secret or a key. They’re commonly used for authorization, assigning a JWT for each subsequent request that allows them to access permitted routes, services, and resources. It’s also commonly used for info exchange between two parties.

JWTs are composed of a Header, Payload, and Signature: 
* Header: contains the type of token (JWT) and signing algorithm
* Payload: contains claims (statements) about the user and additional details
* Signature: takes the other parts together and signs it

Together this comes out as three Base64-URL strings separated by dots. When a user signs in, their credentials are exchanged for their JWT. 