	Table Of Content

Mapping App Factory User Stories with Kubernetes
Story 01 : Defining Environment
How to Implement
Story 02 : Building Artifacts
User Story
How to Implement
Story 03 : Deploying Artifacts
User Story
How to Implement
Option 1: Git Deployment Synchronizer Pattern with Recreation of Pods on Each Build
Option 2: Git Deployment Synchronizer Pattern with Polling
Option 3: Git Deployment Synchronizer with Pub/Sub Pattern
Option 4: Deployment Concept with Rolling Updates (newly introduced in kubernetes)
Summary on Deployment Options:
Managing Multiple Containers in Cloud Environment
Story 04 : View / Download Logs
User Story
How to Implement
Story 05 : Load balancing and domain mapping.
User Story
How to Implement
Story 06 : Update Application Specific Key Value Pairs
User Story
How to Implement
Story 07 : Lifecycle Management Using Tagging Instances (e.g tom.com-app1-1.0.0-dev)
User Story
How to Implement








Mapping App Factory User Stories with Kubernetes

For the App Factory’s next release, the existing main user stories are being implemented. With the new release, kubernetes is used as the underlying container manager. This document describes what are the main user stories available and how to map those stories with kubernetes features provided with best practices.

POCs were tried out to learn kubernetes concepts, map AF existing user stories to kubernetes concepts etc. You can find some of samples at  https://github.com/manjulaRathnayaka/kubernetes_samples. 

Story 01 : Defining Environment

As an organization all the applications developed inside my organization should be isolated from other organizations.
As an organization admin, I should be able choose runtimes(such as Tomcat 8.0.28 with Java 8 and wildFly 8.2.0.Final server) for my developers to deploy web applications. Further I should be able to view the available resource limits for above web application servers such as memory, storage and CPU units.
As an organization admin, I should be able to choose one/more application development life cycles. As an example, for prototyping, development only life cycle is sufficient.
(Above runtime image resource details and chosen life cycle is useful for identifying the billing requirements. Initially, free tier will consist of predefined number of tomcat containers. Applications can utilize those containers based on the deployment option AF supports.)	

How to Implement

Terminology Mapping to Kubernetes
Organization - wso2.com
Namespace - wso2-com
Tenant label on all objects of kubernetes
Resource limits on memory, storage, CPU
resources:
      requests:
        memory: "64Mi"
        cpu: "250m"
      limits:
        memory: "128Mi"
        cpu: "500m"
https://github.com/kubernetes/kubernetes/blob/master/docs/user-guide/compute-resources.md
Development only lifecycle
Label on Dev Pods
metadata:
  labels:
    environment: Development
    tenant: wso2.com
    tier: free



Development and Production lifecycle
Label on Dev Pods
metadata:
  labels:
    environment: Development
    tenant: wso2.com
    tier: free
Label on Prod Pods
metadata:
  labels:
    environment: Production
    tenant: wso2.com
    tier: free

Story 02 : Building Artifacts
User Story
As a developer, I should be able to use my existing source code at github or upload from filesystem, compile and produce deployable artifacts.
As a developer, I should be able to create application from the scratch, compile and produce deployable artifacts.
As a developer, I should be able to commit changes and verify changes on application server.

How to Implement

Builder clone the source code from given repo URL and build an artifact(war files) or image based on build request information. The base image is available in the build request. Built artifact or image is pushed to the git artifact repository or to the docker registry.


Story 03 : Deploying Artifacts
User Story
As a developer I should be able to deploy a built artifact of an application inside a corresponding runtime in a respective lifecycle stage. Furthermore, I should be able to edit the code in my application and after re-deploying the changes should be reflected in the runtime.

E.G. I am a developer and I should be able to deploy my Java web application inside Tomcat or my CAR file inside an ESB.



How to Implement
Following deployment options were identified.

Option 1: Git Deployment Synchronizer Pattern with Recreation of Pods on Each Build



Pros
Cons
Match with the existing artifact deployment story because AF already push build artifacts to git repo.
Deployment delay because on every build, new pods get created and application get deployed.
User can deploy multiple applications in a single container but one deployment will cause issues(restart) to other applications.
Reverting to an old build is not simple. If we are to provide this functionality, versioning should be fixed in AF side.
If the web server is lightweight, startup is fast. 


Same application can be deployed on multiple versions of web servers, on multiple web servers because built artifact is not bundled with the image.




Option 2: Git Deployment Synchronizer Pattern with Polling


Pros
Cons
Match with the existing artifact deployment story because AF already push build artifacts to git repo.
Network overhead because every pod keep on pulling artifacts in every n seconds. Polling model is not scaling up.
User can deploy multiple applications in a single container.
Reverting to an old build is not simple. If we are to provide this functionality, versioning should be fixed in AF side.
No downtime for web server.


Same application can be deployed on multiple versions of web servers, on multiple web servers because built artifact is not bundled with the image.



Option 3: Git Deployment Synchronizer with Pub/Sub Pattern

Pros
Cons
Match with the existing artifact deployment story because AF already push build artifacts to git repo.
Additional Message broker is required.
User can deploy multiple applications in a single container.
Reverting to an old build is not simple. If we are to provide this functionality, versioning should be fixed in AF side.
No downtime for web server.
There is a significant network overhead due to git synchronizer containers are listening to topics.
Same application can be deployed on multiple versions of web servers, on multiple web servers because built artifact is not bundled with the image.


Option 4: Deployment Concept with Rolling Updates (newly introduced in kubernetes)

Each new build generates a docker image with a new tag. Tag should reflect the current build time.
REPOSITORY                         TAG                   IMAGE ID            CREATED             VIRTUAL SIZE
user/tomcat                      18-11-2015-17-03      7626f46871b8       18 hours ago        358 MB
user/tomcat                      18-11-2015-17-02      6f16839130f2        18 hours ago        358 MB

In rolling updates, currently deployed container is replaced with new container based on new image.

Pros
Cons
Matches with micro service concepts. Image is created with application itself.
For every build, pods are recreated and it takes time if the application server is heavy weight.
Reverting to an old build is simple.
Creating an image with other tenant applications are complex hence supporting multiple apps on a single container is complex.

Summary on Deployment Options:
Git based deployment synchronizing method is suitable for heavy weight application servers such as wso2 application server, wso2 ESB etc.
Rolling update based deployment method is suitable for lightweight application servers such as tomcat, wildFly, php, nodejs application servers.
Hence both methods should be supported by AF and it should be a configuration option for runtimes. For example, if user selects to deploy java web application on wso2as, wso2as is considered as a heavy weight application server hence git based deployment synchronizing method is used for application deployment. If user selects wildFly as the web application server, rolling update based deployment is used. 

Managing Multiple Containers in Cloud Environment
With the introduction of container per build causes to have many containers running on a cloud environment when users try to evaluate the app cloud. 
For all free tier customers, each container will be deleted after running for a configured time(1day). If a user tries to use it more than 1 day, user has to activate the runtime again using AF UI. Load balancer level usage tracking was not considered because this applies only for free trial users and this feature is not used for paid accounts. This feature can be implemented based on further use cases.
Given tenant is allowed defined number of containers(say 10 containers: 6 tomcat instances + 4 wildFly instances). These rules are evaluated based on tier configurations and restrict user creating more application etc. Tier configurations will be further evaluated after initial implementation is completed.


Story 04 : View / Download Logs
User Story
As a developer, qa I should be able to view runtime logs corresponding to a certain application version he/she intend to view. 
How to Implement
Basically in this story kubernetes itself provide an api to view logs of a running pod. Through this capability we can allow to view the runtime logs of a current pod for the user. But this mechanism is not persistent, when thinking of a persistence and centralized model for logs, we have to think beyond the provided api by kubernetes. So we came up with a solution as below,

Basically we have to use an agent inside the pod that pushes logs out side from the pod (to a network host) generated by each servers. (For this  we can use logstash, fluentd .etc)  This agent is maintained as a separate container inside the pod. logging storage is mounted as a volatile volume to both server and agent containers.

Then we should use a log analysing tool for centralize the and persist the logs. This tool should receive the logs from a network host and index them. (For this we can use WSO2 DAS, WSO2 Log Analyser, Elasticsearch .etc)

Finally we can query the indexing tool for logs from the AF layer on top and provide the required results for the end user. 
Following is the deployment architecture that we came up for the log download user story.


Story 05 : Load Balancing and Domain Mapping.
User Story
As a developer, qa, devop I need my application to be available all the time using a single URL corresponding to the lifecycle stages that I have access to.

e.g. I am a developer and I need to access the application version deployed in my preferred runtime using http://apps.wso2.com/tom.com-app1-1.0.0-dev/

How to Implement
When a user clicks a link to launch an application deployed in a given runtime, The request will reach an nginx server either running inside a node or deployed externally which will route the request to a service which fronts containers maintained via a replication controller. 

The Ingress kind which comes with kubernetes allows an ingress controller to be deployed in as a container which will have an nginx instance running inside. The controller application talks to the Ingress endpoint of the API Server running on the master node and constantly update its nginx configuration. A sample domain name resolution is given below.
Please follow the read me in here to follow an example.
  
Story 06 : Update Application Specific Key Value Pairs 
User Story
As a developer I should be able to define key value pairs in my application. I should also be able to change the values of those variables and use the updated values in the runtime of the application.
	The example variables user is expecting to keep in the applications environment:
mysql username password 
api keys 
Specially in ESB app type, user should be able to keep the endpoint reference in xml format in the application environment.
As a qa I should able to update key value pairs in application from the testing environment.
     
How to Implement




Story 07 : Lifecycle Management Using Tagging Instances (e.g tom.com-app1-1.0.0-dev)
User Story
As a developer, qa, devops, a runtime should be available for all my applications and all the versions in each application. And also as a developer, qa, devop I should be able to promote or demote my application to a stage that I have the permissions to.
How to Implement




For each application version of each organization in AF needs to maintain a container based on an image. Each environment needs to have different containers running for each application version as well. Each environment will have variables with different values specific to that particular environment. In order to achieve this using Kubernetes, the labels and the label selectors are used. As soon an application version gets built, a new container will be spawned for it. This container will have a label which will identify the tenant domain of the organization, application and it’s version, lifecycle stage and build id. Additionally AF will also maintain a label which identifies the credibility of the user account stating whether it belongs to a free tier or a paid tier.

Once a build is triggered the built artifact is added to the docker registry associated with a tag which will self explain the information related to that application version. Triggering a new build will incur the creation of a new artifact which will have the same information except an updated build id. Hence it will have a new tag. An application version running on a certain environment will have access to the environment variable values defined in that particular environment. These values will be strictly available for that environment. For example if the application uses a MySQL database the username and the password of the MySQL server running in that environment will be evaluated by the application to be the valued defined for that environment. 

When an application version is promoted to a certain environment, the artifact will get a new “environment” label denoting the promoted environment. The environmental variable values for the newly promoted environment will be different and the application will be using the new values in its promoted runtime. The application code does not need to change since it reads the MySQL username and password values defined for the server running in the new environment using environmental variables.

