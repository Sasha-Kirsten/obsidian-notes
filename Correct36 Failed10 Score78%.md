

Scheduling

| Failed                                                                                                                                                            | Answers                                                                                       |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| When using the kubelet alone, without involving other Kubernetes control plane components, it is possible to create replicas, deployments, or services.           | False                                                                                         |
| What is the minimum value that can be set for CPU resource requests in Kubernetes?                                                                                | 1m CPU                                                                                        |
| The kubectl utility relies on the presence of the Kubernetes API server, and if the API server is not available, kubectl commands will not work.                  | True                                                                                          |
| In Kubernetes, what mechanism allows you to filter and view different objects based on categories or criteria, such as their type, application, or functionality? | Labels and selectors                                                                          |
| How do you specify labels in a Kubernetes pod definition file?                                                                                                    | Use the "labels" field under the "metadata" section and provide labels in a key-value format. |
| What can be done to manually schedule a pod to a specific node in Kubernetes when there is no scheduler monitoring and scheduling the nodes?                      | Set the NodeName field in the pod manifest to the desired node name.                          |
| Where are the labels defined for the pods in a ReplicaSet?                                                                                                        | Under the template section of the Replicaset definition file.                                 |
| How can you limit a pod to run on a specific node in Kubernetes?                                                                                                  | Add a label to the node and use nodeSelector in the pod's spec section.                       |
| What are the key distinctions between static pods and DaemonSets in Kubernetes?                                                                                   | All of the above statements are true.                                                         |
| What approach can be used to specify the path for static pod definition files when not directly specifying it in the kubelet.service file?                        | Creating a separate config file and defining the directory path as ‘staticPodPath’            |
|                                                                                                                                                                   |                                                                                               |
|                                                                                                                                                                   |                                                                                               |


Security

  
Total 97. Correct 68. Failed 29. Score 70%


| Failed                                                                                                                                                                  | Answers                                                                                     |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| What is a service account in Kubernetes?                                                                                                                                | An account used by an application to interact with a Kubernetes cluster                     |
| Which of the following statements is true about the default behavior of kubectl tool?                                                                                   | kubectl looks for a file named config under a directory .kube in the user's home directory. |
| Can you edit the service account of an existing deployment in Kubernetes?                                                                                               | Yes, by modifying the deployment manifest file and updating the service account field.      |
| Which field can be used to provide the contents of a certificate itself instead of using certificate-authority and the path to the file?                                | certificate-authority-data                                                                  |
| Which of the following solutions support Kubernetes network policies?                                                                                                   | Kube router, calico, and weave-net                                                          |
| Which authentication methods can be used to control access to the API server in a Kubernetes environment, as mentioned in the given content?                            | All of the options are correct                                                              |
| What is the purpose of the "library" in the image name (library/nginx)?                                                                                                 | It is the default account where Docker's official images are stored.                        |
| What is the kubectl command to change the current context?                                                                                                              | kubectl config use-context <context\>                                                       |
| Which keyword is used in a cluster role definition file to create a cluster role?                                                                                       | kind: ClusterRole                                                                           |
| When configuring security settings at the pod level, what happens to the settings?                                                                                      | They apply to all containers within the pod.                                                |
| What is the purpose of a cluster role binding object in Kubernetes?                                                                                                     | To link a cluster role to a user/group                                                      |
| What is Kubectl Proxy used for?                                                                                                                                         | To access the kube-api server via an HTTP proxy service.                                    |
| What is the purpose of a RoleBinding object in Kubernetes?                                                                                                              | It links a user object to a role.                                                           |
| What is the role of the node authoriser in Kubernetes cluster?                                                                                                          | Handles requests from the kubelets on nodes to the kube-apiserver                           |
| Which of the following is a subgroup of the named group in Kubernetes API?                                                                                              | All of the options are correct                                                              |
| In a Kubernetes cluster, what determines the actions and operations a user can perform once they have been authenticated?                                               | Authorization mechanisms                                                                    |
| What happens when you configure security settings at both the pod and container levels in Kubernetes?                                                                   | The settings at the container level override the settings at the pod level.                 |
| How does Kubernetes manage user accounts by default?                                                                                                                    | Kubernetes uses a third-party identity service like LDAP to manage user accounts.           |
| What are the two groups into which the Kubernetes APIs responsible for cluster functionality are categorized?                                                           | Core group and named group                                                                  |
| What are the characteristics of tokens generated by the Kubernetes Token Request API?                                                                                   | Audience bound, time bound, and object bound                                                |
| What approach is commonly used to implement authorization in a Kubernetes environment, where users are assigned specific permissions based on their group associations? | Role-based access control (RBAC) for defining user permissions                              |
| What is the purpose of the named group APIs in Kubernetes?                                                                                                              | To organize and provide access to newer features                                            |
| Which of the following API groups contain core functionality in Kubernetes?                                                                                             | core group                                                                                  |
| What are the two sections of the RoleBinding object?                                                                                                                    | Subjects and RoleRef                                                                        |
| What statement/s is/are true about the service account of an existing pod in Kubernetes?                                                                                | The service account is set when the pod is created and cannot be changed afterwards.        |
| Which of the following statements are true about the resources in the apps subgroup of the named group in Kubernetes API?                                               | Each resource in the apps subgroup has a set of actions associated with it.                 |
| Which of the following statements is true about using KubeConfig in kubectl?                                                                                            | KubeConfig is a file that contains Kubernetes configuration information.                    |
| What is the kubectl command to use a kubeconfig file other than the default one?                                                                                        | kubectl config view --kubeconfig=my-config                                                  |
| Can you create or view users directly within a Kubernetes cluster?                                                                                                      | No, Kubernetes does not support creating or viewing users within the cluster.               |
Storage

| Failed                                                                                                                                            | Answers                                                              |
| ------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| What command is used to list the created volumes in Kubernetes?                                                                                   | kubectl get persistentvolume                                         |
| What are the different access modes available for a volume in Kubernetes?                                                                         | readonlymany, readwriteonce, readwritemany                           |
| Which of the following fields can be used in the pod definition file to configure an AWS Elastic Block Store volume as the storage or the volume? | awsElasticBlockStore                                                 |
| What is the role of storage drivers in the Container Storage Interface (CSI) standard?                                                            | To implement the set of remote procedure calls defined by CSI        |
| What happens when you run a container based on a Docker image using the docker run command?                                                       | A new writeable layer is created on top of the existing image layer. |
| Which section of the pod definition file is used to mount the created volume to a specific storage solution in the host?                          | hostPath                                                             |
| What is the purpose of Docker's writable layer?                                                                                                   | To store data created by the container                               |
| What are two types of mounts available in Docker?                                                                                                 | Volume and bind mounting                                             |
| Which command is used to create a volume in Docker?                                                                                               | docker volume create                                                 |
| What is the purpose of Docker storage drivers?                                                                                                    | To enable the layered architecture of Docker images                  |
| What is the name of the mechanism used by Docker to create a copy of a modified file in the read-write layer of a container?                      | Copy on Write                                                        |
| In which folder does Docker store data files related to images and containers?                                                                    | /var/lib/docker                                                      |
| Which option is used to mount a volume in read-write mode inside a Docker container?                                                              | -v                                                                   |
| When multiple containers are created using the same Docker image, which layer is shared by all containers?                                        | The image layer                                                      |
| What command should you run to delete a persistent volume claim?                                                                                  | kubectl delete persistentvolumeclaim <claim-name\>                   |

Cloud Native Observability 

  
Total 49 Correct 35. Failed 14. Score 71%

| Failed                                                                                                                       | Answers                                                                     |
| ---------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Given the following SLI and SLO examples, what does the SLO value represent?                                                 | The maximum allowable latency                                               |
| How many spans are in the following request?                                                                                 | 4                                                                           |
| What is one of the key benefits of observability in dynamic environments?                                                    | Actionable outputs from unexpected scenarios                                |
| What is Prometheus capable of doing in terms of data collection?                                                             | Collecting data from multiple data centers                                  |
| Which of the following monitoring systems rely on a push-based model for data collection, as mentioned in the given content? | Logstash and Graphite                                                       |
| Which of the following is a benefit of a pull-based monitoring system, as mentioned in the given content?                    | Centralized management of target configurations                             |
| What is the purpose of the HTTP server component in Prometheus?                                                              | Allowing retrieval of stored metric data                                    |
| What are the four pieces of information typically included in metrics?                                                       | Metric Name, value, timestamp, and dimensions                               |
| What is the primary purpose of Prometheus, an open-source monitoring tool?                                                   | To collect metric data and provide tools for data visualization             |
| What are the essential components of a log entry in a system or application? (Select all that apply)                         | The timestamp of when the log occurred,A message containing information     |
| What is the primary purpose of an SLO (Service Level Objective) in the context of service reliability?                       | To quantify the reliability of a product to a customer.                     |
| Which of the following statements accurately describes the purpose of logs in a system or application?                       | Logs are historical records that capture information about specific events. |
| Which monitoring tools utilize a pull-based model for data collection, similar to Prometheus?                                | Zabbix and Nagios                                                           |
| How can you expose custom application metrics to Prometheus for tracking?                                                    | Utilize Prometheus client libraries                                         |
|                                                                                                                              |                                                                             |
