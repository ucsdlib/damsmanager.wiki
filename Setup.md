1. Build DAMS Manager Application

    Clone this repo

    ``` sh
    git clone git@github.com:ucsdlib/damsmanager.git
    ```

    Setup ant build.properties

    ``` sh
    catalina.home=/pub/tomcat
    deploy.home=${catalina.home}/webapps
    ```

    Build damsmanager.war and deploy to tomcat

    ``` sh
    ant clean webapp local-deploy
    ```

2. Environment

    Create a directory to hold DAMS Manager config and files

    ```
    DAMSMANAGER_HOME=/pub/damsmanager
    ```

    Copy conf/damsmanager.properties from source codes to this directory and edit the following properties to match your local settings

    ```
    xdre.clusterHostName=http://gimili.ucsd.edu:8080    
    xdre.damsStorageURL=http://gimili.ucsd.edu/dams/api    
    xdre.staging=/pub/data1/dams_staging    
    xdre.tmpFileDir=/pub/damsmanager    
    xdre.solrBase=http://gimili.ucsd.edu:8080/solr/blacklight    
    xdre.defaultDerivatives=2,3,4,5,6    
    xdre.ark.urlBase=http://library.ucsd.edu/ark:    
    xdre.ark.orgCode=20775    
    mail.support=dams-support@ucsd.edu       
    ```

3. Tomcat

    Download Tomcat 7 from http://tomcat.apache.org/download-70.cgi

    Create keystone mykeystore.jks for https connection with keytool and copy it to config/mykeystore.jks

    ```
    keytool -genkey -alias mydomain -keyalg RSA -keystore mykeystore.jks
    ```

    Edit Tomcat conf/server.xml and add to the GlobalNamingResources

    ``` xml
    <Environment name="damsmanager/home" value="/pub/damsmanager" type="java.lang.String"/>
    ``` 

    Edit Tomcat conf/server.xml to enable https connection on port 8443:

    ``` xml
    <Connector port="8443" protocol="HTTP/1.1" SSLEnabled="true"
               maxThreads="150" scheme="https" secure="true"
	       keystoreFile="conf/mykeystore.keystore" keystorepass="xxxxxx"
               clientAuth="false" sslProtocol="TLS" />
    ``` 

    Edit Tomcat conf/server.xml to configure the Realm for LDAP authorization or your organizational method

    ``` xml
     <Realm className="org.apache.catalina.realm.JNDIRealm" debug="99"
        connectionName="xxxxx@ad.ucsd.edu" connectionPassword="xxxxxxxx"
        connectionURL="ldaps://ldap.ad.ucsd.edu:636" referrals="follow"
        userBase="OU=Users,OU=University Library,DC=AD,DC=UCSD,DC=EDU"
        userSearch="(sAMAccountName={0})" userSubtree="true"
        roleBase="OU=Groups,OU=University Library,DC=AD,DC=UCSD,DC=EDU"
        roleName="CN" userRoleName="memberOf" roleSearch="(member={0})"/>
    ``` 

    Start Tomcat.

