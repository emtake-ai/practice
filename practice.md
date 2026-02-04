# AI Training & Inference Tutorial With Emtake’s Eagle AI Module

During AI training and inference practice, you will work with four different command windows.
Please check the command color/label and execute commands in the appropriate terminal.

Command Environments

<span style="color:red;">Ubuntu 22.04 Terminal</span> : red  
<span style="color:blue;">Docker (Synabro) Terminal</span> : blue  
<span style="color:green;">Minicom (Debug) Terminal</span> : green  
<span style="color:violet;">Eagleboard Linux sftp/ ssh Terminal</span> : violet


## 1. Required Materials

### 1) Hardware 

hardware which Provided by EMTAKE<br>
**Eagleboard, Eagle EVK, Camera, USB-C Power Adapter (DC 5V)**

Hardware which Prepared by Trainee<br>
**USB-to-Ethernet Adapter, Network Router**

PC Requirements which Prepared by Trainee<br>
**Ubuntu 22.04, CPU: 5 cores or higher, Memory: 16 GB DDR or higher, GPU: Optional (recommended)**

### 2) Software for Ubuntu (Install Path: /usr/bin)<br>
Software which Provided by EMTAKE<br>
**synabro (AI compiler for AI Eagleboard)**<br>

Installed via APT : docker, git, pip3, minicom<br>
<span style="color:red;"><strong>[Ubuntu 22.04 Terminal]</strong></span>
```text
sudo apt install docker.io
sudo apt install git
sudo apt install python3-pip
sudo apt install nano
sudo apt install minicom
```

Installed via PIP3 : tensorflow, pytorch, keras<br>
<span style="color:red;"><strong>[Ubuntu 22.04 Terminal]</strong></span>
```text
pip3 install tensorflow
pip3 install torch
pip3 install keras
```

Training Model Code which is Sample code provided by EMTAKE
**Example: mobilenet.py**

### 3) Training Data
Provided by EMTAKE : **dataset.zip** which is image dataset (Cat / Dog / Person)
Trainee may add additional data using the same directory structure

[Terminology]<br>

Term	    Description<br>
Synabro	    : AI machine learning / deep learning compiler for Eagle AI Module<br>
Docker	    : Virtualized platform for Linux-based application build & test<br>
pip3	    : Python package manager<br>
nano	    : Text editor in Ubuntu<br>
minicom	    : Debugging tool for Eagleboard<br>
git	Version : control system<br>
TensorFlow	: Google deep learning framework<br>
PyTorch	    : Meta deep learning framework<br>
Keras	    : High-level deep learning API integrated with TensorFlow<br>

Reference Resources<br>

GitHub: https://github.com/emtake-ai<br>
Huggingface : https://huggingface.co/emtake-ai<br>
youtube : https://youtube.com/@emtake-ai<br>

HuggingFace / Google Drive / YouTube (datasets & tutorials)

## 2. Preparation & Pre-Setup

You should login in huggingface.co for being invited by Admin to download below

**Data_for_synabro.tar.gz**
**Synabro_1.3.0-nmp.tar.gz**
**dataset.zip**

#### ① Copy Training Files to Ubuntu PC<br>
<span style="color:red;"><strong>[Ubuntu 22.04 Terminal]</strong></span>
```text
cd ~
git clone https://github.com/emtake-ai/deep-learning.git
cd ./deep-learning
```


#### ② Extract Training Code & Dataset<br>
<span style="color:red;"><strong>[Ubuntu 22.04 Terminal]</strong></span>
```text
cd ~/deep-learning
cp ~/Downloads/dataset.zip .
unzip dataset.zip
```

#### ③ Create Synabro Working Directory<br>
<span style="color:red;"><strong>[Ubuntu 22.04 Terminal]</strong></span>
```text
cd ~
mkdir synabro
cd synabro
cp ~/Downloads/Data_for_synabro.tar.gz .
cp ~/Downloads/Synabro_1.3.0-nmp.tar.gz .
cp ~/Downloads/Synabro-SDK-User-Guide.pdf .
```

## 3. Synabro Installation & Training

#### ① Extract Synabro Packages<br>
<span style="color:red;"><strong>[Ubuntu 22.04 Terminal]</strong></span>
```text
tar -xvf Data_for_synabro.tar.gz
tar -xvf Synabro_1.3.0-nmp.tar.gz
```
#### ② Build Synabro Docker Image

Move to Synabro directory:<br>
<span style="color:red;"><strong>[Ubuntu 22.04 Terminal]</strong></span>
```text
cd synabro
```
CPU Build : <br>
<span style="color:red;"><strong>[Ubuntu 22.04 Terminal]</strong></span>
```text
sudo docker build --build-arg device=cpu -t synabro:1.3.0 .
```
GPU Build :<br> 
<span style="color:red;"><strong>[Ubuntu 22.04 Terminal]</strong></span>
```text
sudo docker build --build-arg device=gpu -t synabro:1.3.0 .
```
(Build time: ~20–30 minutes)

#### ③ Run Synabro Docker<br>
<span style="color:red;"><strong>[Ubuntu 22.04 Terminal]</strong></span>
```text
cd ~/deep-learning
sudo docker run -it --rm -v .:/synabro -v <DATA_FOR_SYNAPRO_PATH>:/root/.local/synabro/data synabro:1.3.0 /bin/bash
```

GPU Mode<br>
<span style="color:red;"><strong>[Ubuntu 22.04 Terminal]</strong></span>
```text
sudo docker run -it --gpus all --rm -v .:/synabro -v <DATA_FOR_SYNAPRO_PATH>:/root/.local/synabro/data synabro:1.3.0 /bin/bash
```

#### ④ Train Model on PC<br>
<span style="color:blue;"><strong>Docker (Synabro) Terminal</strong></span>
```text
cp ./model-sample/models/Keras/mobilenet.py .
python3 mobilenet.py
```

#### ⑤ Verify Training Output

Generated file: mobilenet.keras

4. AI Compilation with Synabro

#### ① Copy Trained Model<br>
<span style="color:blue;"><strong>Docker (Synabro) Terminal</strong></span>
```text
cp mobilenet.keras /root/.local/synabro/data/modelzoo/keras
```

#### ② Edit models.json<br>
<span style="color:blue;"><strong>Docker (Synabro) Terminal</strong></span>
```text
sudo apt install nano
nano /root/.local/synabro/share/models.json
```

Before

"keras/resnet50": {
  "name": "resnet50",
  "framework": "keras",
  "path": "keras/resnet50.keras",
  "mean": [123.68,116.779,103.939],
  "scale": 1
}


After

"keras/**mobilenet**": {
  "name": "**mobilenet**",
  "framework": "keras",
  "path": "keras/**mobilenet**.keras"
}


Save: Ctrl + S in nano editor
Exit: Ctrl + X in nano editor

#### ③ Compile Model<br>
<span style="color:blue;"><strong>Docker (Synabro) Terminal</strong></span>
```text
synabro --net keras/mobilenet
```

Check output:<br>
<span style="color:blue;"><strong>Docker (Synabro) Terminal</strong></span>
```text
ls ./output/mobilenet/mobilenet.lne
```

#### ④ Copy Output<br>
<span style="color:blue;"><strong>Docker (Synabro) Terminal</strong></span>
```text
cp ./output/mobilenet/mobilenet.lne .
exit
```

## 5. Eagleboard Setup & Deployment

#### ① Connect Debug Cable

Connect 5-pin USB debug cable between Eagleboard and PC<br>


#### ② Run Minicom<br>
<span style="color:red;"><strong>[Ubuntu 22.04 Terminal]</strong></span>
```text
sudo minicom -s
```

You should set the Serial Setup as below

**Device: /dev/ttyUSB0**
**Hardware Flow Control: No**

Save as default


#### ③ Power On Eagleboard

Observe Linux boot log


Login:
**ID: root**
**PW: root**

#### ④ Network Setup<br>
<span style="color:green;"><strong>Minicom (Debug) Terminal</strong></span>
```text
ifconfig -a
```
you can see the network interface name in Minicom (Debug) Terminal<br>

<span style="color:green;"><strong>Minicom (Debug) Terminal</strong></span>
```text
dhclient <network_interface name>
ifconfig
```

#### ⑤ Transfer Files via SFTP<br>
<span style="color:red;"><strong>[Ubuntu 22.04 Terminal]</strong></span>
```text
cd ~/deep-learning
sftp root@192.168.x.x
```
<span style="color:violet;"><strong>Eagleboard Linux sftp/ ssh Terminal</strong></span>
```text
cd amif_demo
put deploy_classification.py
cd LNE/Detection
put mobilenet.lne
quit
```

## 6. AI Inference & Result Verification

#### ① Run Inference<br>
<span style="color:red;"><strong>Ubuntu 22.04 Terminal</strong></span>
```text
cd ~/deep-learning
ssh root@192.168.x.x
```

<span style="color:violet;"><strong>Eagleboard Linux sftp/ ssh Terminal</strong></span>
```text
cd ~/aimf_demo
python3 deploy_classification.py
```

#### ② View Results

Open browser & put the below 
http://192.168.x.x:5000


Check real-time camera inference results