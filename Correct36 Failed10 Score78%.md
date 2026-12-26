

Failed

Answers

When using the kubelet alone, without involving other Kubernetes control plane components, it is possible to create replicas, deployments, or services.

False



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
