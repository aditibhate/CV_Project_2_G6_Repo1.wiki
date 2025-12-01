### Training on Cloud Using NAIRR (Jetstream)

<p align="justify"> To train our waste detection model efficiently, we used cloud computing resources provided through NAIRR (National AI Research Resource). This allowed us to access GPU-powered virtual machines for running Jupyter Lab and executing our YOLOv8 training notebook. Below is the full setup process, including prerequisites, instance creation, and launching the training environment. </p>

* Prerequisite: ACCESS ID

<p align="justify"> Before using NAIRR cloud resources, we first had to create an ACCESS ID. This ID is required for authentication and allocation of cloud credits. Graduate students can apply for an ACCESS ID at the following link: </p>

* https://access-ci.org/get-started/for-graduate-students/

* Log In to Jetstream Cloud
<p align="justify"> We began by signing into the Jetstream cloud platform using the official login guide. This step grants access to the dashboard where virtual machine instances are created and managed. </p>


* https://docs.jetstream-cloud.org/getting-started/login/

* Create Your First Cloud Instance
<p align="justify"> Next, we created a cloud instance following the instructions provided in Jetstream’s "First Instance" guide. This process includes choosing a machine type, enabling tools, and preparing the environment for GPU-powered workloads. </p>

Documentation:

* https://docs.jetstream-cloud.org/getting-started/first-instance/

* Instance Selection

> Choose g3.xl or a larger GPU instance

> If g3.xl is not available immediately, refresh or try again later

> Select Yes to enable the Web Desktop option

<p align="center">
<img height="500" alt="Screenshot 2025-11-30 at 20 40 55" src="https://github.com/user-attachments/assets/93c77770-4acd-4c64-872e-df51865c079d" />
<br>
<span><b> Fig 1: Instance is Ready</b></span>

***

<p align="center">
<img height="500" alt="Screenshot 2025-11-30 at 20 41 06" src="https://github.com/user-attachments/assets/4bdc2ddf-fbc4-4c8c-a705-6e7bd8cf78ea" />
<br>
<span><b>Fig 2 : Connect with Desktop</b></span>

***


<p align="justify"> This ensures that we have a strong enough GPU to run YOLOv8 efficiently while also enabling browser-based access to Jupyter Lab. </p>

* Launch Jupyter Lab

Once the instance is running:

> module load miniforge

> jupyter lab

<p align="justify"> These commands load the Python environment and start Jupyter Lab inside the cloud machine. We then connect to Jupyter Lab through our browser and open the YOLOv8 training notebook. </p>

* Open the Notebook and Install Dependencies
<p align="justify"> After launching Jupyter Lab, we uploaded or opened our training notebook. Before starting training, we installed all required dependencies such as Ultralytics (YOLOv8), TensorBoard, and any other libraries needed by the notebook. </p>

Example:

> pip install ultralytics

> pip install matplotlib

> pip install tensorboard

<p align="justify"> Once installation was complete, we ran the notebook cells and began training the model on the GPU-powered cloud instance. </p>

<p align="center">
<img height="500" alt="Screenshot 2025-11-30 at 20 42 53" src="https://github.com/user-attachments/assets/1d6c54ee-05c2-443c-b838-03cc35f0fc5e" />

<br>
<span><b>Fig 3 : Download the Dataset</b></span>

***

<p align="center">
<img height="500" alt="Screenshot 2025-11-30 at 20 43 17" src="https://github.com/user-attachments/assets/db749199-1d69-4935-adbb-45f0e87f2e7e" />


<br>
<span><b>Fig 4 : Start the Training</b></span>
