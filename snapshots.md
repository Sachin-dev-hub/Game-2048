# snapshots

22:39
1. EC2 launches
2. AWS CLI installed
3. AWS configure
4. Kuebctl installed
5. Eksctl installed
6. Install EKS
* eksctl create cluster --name my-cluster --region us-east-1 --fargate
* aws eks update-kubeconfig --name my-cluster --region us-east-1
7. Create fargate profile
* eksctl create fargateprofile --cluster my-cluster --region us-east-1 --name alb-sample-app --namespace game-2048
* kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.5.4/docs/examples/2048/2048_full.yaml
 
[root@ip-172-31-74-51 ~]# kubectl get pod -n game-2048
NAME                               READY   STATUS    RESTARTS   AGE
deployment-2048-7bf64bccb7-26k6t   1/1     Running   0          2m12s
deployment-2048-7bf64bccb7-ggj7j   1/1     Running   0          2m12s
deployment-2048-7bf64bccb7-lhsvj   1/1     Running   0          2m12s
deployment-2048-7bf64bccb7-mg86h   1/1     Running   0          2m12s
deployment-2048-7bf64bccb7-vptww   1/1     Running   0          2m12s
[root@ip-172-31-74-51 ~]# kubectl get svc -n game-2048
NAME           TYPE       CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
service-2048   NodePort   10.100.142.101   <none>        80:32491/TCP   4m2s
 
We have created the deployment, service and ingress resource. Check deployment file in apply command
In the external-ip there is none. Means there is no ingress controller to create ALB for this deployment
 
root@ip-172-31-74-51 ~]# kubectl get ingress -n game-2048
NAME           CLASS   HOSTS   ADDRESS   PORTS   AGE
ingress-2048   alb     *                 80      6m51s

 
Address is null to access the application to outside the world
8. commands to configure IAM OIDC identity provider.
* eksctl utils associate-iam-oidc-provider --cluster my-cluster --approve
* IAM OIDC is need because the ingress controller is pod. A pod want to talk to AWS resources. For this the ingress controller/pod wants a IAM roll
10. The ALB controller/pod need to use AWS resources, so pods need a access. So we need to create policy for this
Download IAM policy
curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.11.0/docs/install/iam_policy.json
11. Create IAM policy
* aws iam create-policy \
    --policy-name AWSLoadBalancerControllerIAMPolicy \
    --policy-document file://iam_policy.json
12. Create IAM role
eksctl create iamserviceaccount --cluster=my-cluster --namespace=kube-system --name=aws-load-balancer-controller --role-name AmazonEKSLoadBalancerControllerRole --attach-policy-arn=arn:aws:iam::760458216834:policy/AWSLoadBalancerControllerIAMPolicy --approve
 
13. We will create the helm chart to create ALB controller
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
Add helm repo
helm repo add eks https://aws.github.io/eks-charts
helm repo update eks
14. Install helm chart
* Enter your cluster name, VPC id and region
# helm install aws-load-balancer-controller eks/aws-load-balancer-controller --namespace kube-system --set clusterName=my-cluster --set serviceAccount.create=false --set serviceAccount.name=aws-load-balancer-controller --set region=us-east-1 --set vpcId=vpc-056b764b7a86fafaa
 
* kubectl get deployment -n kube-system aws-load-balancer-controller
 
[root@ip-172-31-74-51 ~]# kubectl get deployment -n kube-system aws-load-balancer-controller
NAME                           READY   UP-TO-DATE   AVAILABLE   AGE
aws-load-balancer-controller   2/2     2            2           3m3s
 
* The Aws-load-balancer-controller creates the load balancer > check at the EC2 tab
*  
[root@ip-172-31-74-51 ~]# kubectl get ingress -n game-2048
NAME           CLASS   HOSTS   ADDRESS                                                                   PORTS   AGE
ingress-2048   alb     *       k8s-game2048-ingress2-184c5765e8-1974311709.us-east-1.elb.amazonaws.com   80      51m
[root@ip-172-31-74-51 ~]# 
 

 

 

 

 

 

 

 

 



