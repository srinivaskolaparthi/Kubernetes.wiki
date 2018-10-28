$ minikube start --vm-driver=kvm
Starting local Kubernetes cluster...
Starting VM...
E0409 09:36:09.737093   19497 start.go:116] Error starting host: Temporary Error: Error configuring auth on host: Too many retries waiting for SSH to be available.  Last error: Maximum number of retries (60) exceeded.
 Retrying.

Solution)Issue below command to reolve it:
minikube delete