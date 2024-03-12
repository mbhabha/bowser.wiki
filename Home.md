Welcome to the bowser wiki!



[In Java, what is the simplest way to create an SSLContext with just a PEM file](https://stackoverflow.com/questions/50025086/in-java-what-is-the-simplest-way-to-create-an-sslcontext-with-just-a-pem-file)

    Use certbot on your server to generate the certificate. I use the command "certbot certonly -d myawesomedomain.com"

    I use the following code to convert that certbot certificate into a java SSLContext: https://github.com/mirraj2/bowser/blob/master/src/bowser/SSLUtils.java
