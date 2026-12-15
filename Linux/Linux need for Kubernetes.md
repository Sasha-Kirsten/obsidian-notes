
It is important to know how to use the Linux commands when operating Kubernetes:

For instance, "kubectl create pod nginx --image=nginx --dry-run=client -o yaml > pod_nginx.yaml", the arrow is outputing the pod file into a yaml called pod_nginx.yaml. Command like these are important to use when performing tasks with Kuberentes.

Another examples is that we use vi: sudo vi pod_nginx.yaml. We use vi to edit the pod yaml file, and use kubectl to accept the new changes in the pod yaml file. 


The more examples of linux commands you need to know for Kubernetes exams like CKAD and CKA:

1. Exam Environment Setup:
	1. alias -> alias k=kubectl
	2. source -> <(kubectl completion bash) 
	   complete -o default -F __ start_kubectl k
	3. export -> export do="--dry-run=client -o yaml"
	4. cat -> cat <<EOF >> ~/.vimrc
		set tabstop=2
		set shiftwidth=2
		set expandtab
		set number
		EOF
		
   2. Text, YAML and Secret Manipulation (CKAD and CKA)
	   1. base64 -> k logs my-pod | grep -i -C 3 "error"
			   -> k get pod my-pod -o yaml | grep -A 5 "env:"
	   2. sed and awk -> sed -i 's/namespace: dev/namespace: prod/g' deploy.yaml
				   -> k get pods -o wide | awk '{print $1, $7}'
	   3. wc and sort -> k get pods --no-headers | wc -l
	   
   3. Networking and Connectivity Testing (CKAD and CKA)
	   1. curl -> curl -m 2 https://my-service.default.svc.cluster/local:8080
		   -> curl -H "Host: app.example.com" http://<NODE_IP>:<NODE_PORT>
	   2. nslookup -> nslookup my-service.my-namespace.svc.cluster.local 
	   3. ss -> ss -tulpn | grep -E "6443|10250"
	   
   4. Node and Systemd Troubleshooting (Primarily CKA)
	   1. systemctl -> systemctl status kubelet
				-> systemctl daemon-reload && systemctl restart kubelet
	   2. journalctl -> journalctl -u kubelet -n 50 --no-pager
	   3. crictl -> crictl ps
			   -> crictl logs <CONTAINER_ID>
			   
   5. Certificate and Storage (Primarily CKA)
	   1. openssl -> openssl x509 -in /etc/kubernetes/pki/apiserver.crt -text -nout | grep -E "Not After|DNS:"
	   2. df and lsblk -> df -h






