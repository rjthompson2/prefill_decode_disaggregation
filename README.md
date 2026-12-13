Prerequisites
A running Kubernetes (K8s) environment with GPUs

Run cd utils && bash install-minikube-cluster.sh

Instructions for prerequisites
https://github.com/vllm-project/production-stack/blob/main/tutorials/00-install-kubernetes-env.md#prerequisites

Deployment
vLLM Production Stack can be deployed via helm charts. Clone the repo to local and execute the following commands for a minimal deployment:

git clone https://github.com/vllm-project/production-stack.git
cd production-stack/
helm repo add vllm https://vllm-project.github.io/production-stack
helm install vllm vllm/vllm-stack -f tutorials/assets/values-01-minimal-example.yaml
The deployed stack provides the same OpenAI API interface as vLLM, and can be accessed through kubernetes service.

To validate the installation and and send query to the stack, refer to this example.

Uninstallation
To uninstall the stack, run:

helm uninstall vllm

Disaggregation Set-Up
https://docs.vllm.ai/projects/production-stack/en/vllm-stack-0.1.4/tutorials/disagg.html

prefill - g5.xlarge - Deep Learning Base OSS Nvidia Driver GPU AMI (Ubuntu 22.04) AMI
decode - g6e.xlarge - Deep Learning Base OSS Nvidia Driver GPU AMI (Ubuntu 22.04) AMI
router  - c7i.large - Default AMI

Normal LLM - g6e.xlarge

S3 bucket
model - Qwen3-0.6B

security group named disaggregated-llm-sg
Port	Protocol   Source	                          Purpose
22	    TCP	       Your IP only	                      SSH administration, if used
8000	TCP	       Your IP / application	          Router API
8100	TCP        Router security group	          Prefill vLLM
8200	TCP	       Router security group	          Decode vLLM
5600	TCP	       GPU instance security group	      NIXL side channel
5601	TCP	       GPU instance security group	      NIXL side channel

prefill & decode
# Verify NVIDIA GPU and drivers
nvidia-smi

# Verify Docker
docker --version

# Install Python tooling
sudo apt update
sudo apt install -y python3-pip python3-venv git

# Install NIXL
pip install nixl
