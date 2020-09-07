## System requirements 

**Host machine:** The host machine should have at least 1 dedicated NVIDIA graphics card, and NVIDIA-CUDA toolkit installed. Number of CPU cores > 8 preferable.  

**Yass:** Yass is written on a Python platform. It requires dedicated NVIDIA graphics card(s) (AMD not supported), python modules, Pytorch (machine learning library), NVIDIA toolkit and CUDA libraries to run. To install Yass, check the documentation at [Yass](https://github.com/paninski-lab/yass). Follow the documentation at [NVIDIA-ToolKit Installation](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#introduction) for installing NVIDIA toolkit. Cuda library installation is typically provided as an option during installation of NVIDIA toolkit. 

**Vision:** Vision doesn't require GPUs or CUDA libraries to run, but having GPUs definitely helps mitigate use of CPU resources. Specific calculations such as EI and STA are done on multiple processors. 

**Slack:** A dedicated slack channel under an existing slack group is required to message status of processes running in host machines. Slack webhook integration needs to be set up for individual machines for the slack channel receiving the messages. Json payload - a web based API for forwarding messages to specific URLs, can be modified to send customized, emoji/emoticon-laden messages to slack :dizzy: