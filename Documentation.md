# Part One
- https://pet2cattle.com/2021/04/k3s-join-nodes

### What Does Advertising Mean?
![Screenshot from 2022-03-22 14-55-27](https://user-images.githubusercontent.com/35340733/159497873-2af29eeb-1c03-432f-b438-93534e407c45.png)

Advertising, in the context of computer networking, is the router characteristic for broadcasting network updates and changes. [source](https://www.techopedia.com/definition/24786/advertising)

# Part Two
### Helpful articles
- [Deploy an app on k8s from A to Z (2020)](https://www.magalix.com/blog/deploying-an-application-on-kubernetes-from-a-to-z)
- [ Deploy your first app - dev.to article (2020)](https://dev.to/fransafu/the-first-experience-with-k3s-lightweight-kubernetes-deploy-your-first-app-44ea)
- [K8s API](https://kubernetes.io/docs/reference/kubernetes-api/)
- [K8s API Conventions](https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md#api-conventions)
- [K8s basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/)
- [Kubectl CLI reference](https://kubernetes.io/docs/reference/kubectl/)
- [K8s examples](https://github.com/kubernetes/examples)
- [K8s tutorial - Exposing an external IP Address](https://kubernetes.io/docs/tutorials/stateless-application/expose-external-ip-address/)
- [Ingress API reference [networking.k8s.io/v1]](https://docs.openshift.com/container-platform/4.7/rest_api/network_apis/ingress-networking-k8s-io-v1.html)
- [Service API reference](https://kubernetes.io/docs/reference/kubernetes-api/service-resources/service-v1/)
- [Dealing with Ports](https://www.bmc.com/blogs/kubernetes-port-targetport-nodeport/)

# Part Three
## k3s vs k3d: What is the difference?
_"k3d is a wrapper of k3s but one of the apparent differences is that k3s deploys a virtual machine-based Kubernetes cluster while k3d deploys Docker-based k3s Kubernetes clusters."_ [source](https://thechief.io/c/editorial/k3s-vs-k3d/)

# Bonus Part
- [Install Gitlab locally - Gitlab Docker Images](https://docs.gitlab.com/ee/install/docker.html)

# Tips
- use the precious `kubectl explain`
- use `kubectl logs -f POD_NAME` to follow container behaviour
- don't hesitate to increase the RAM amount of your Vagrant machines
- increase the Storage space of your 42-xubuntu VM