# WaterTAP Academy Installation Guide

## Getting Started

### 1. Creating a personal GitHub account
While a GitHub account is not necessary to download or use WaterTAP, it is necessary to interact with issues, pull requests, and discussion boards. Visit the [GitHub documentation page](https://docs.github.com/en/get-started/start-your-journey/creating-an-account-on-github) for more information on GitHub accounts or other features.

### 2. Installing Miniforge

Download Miniforge for your system from this [website](https://conda-forge.org/download/). The "latest" version is recommended.

![Miniforge Download](https://github.com/user-attachments/assets/83b467f9-c2d6-499f-97ce-1cf00e31d32e)

Run the downloaded installer to start the guided installation process. When prompted to choose options, it is OK to use the default (i.e. already selected) value(s).

> [!NOTE - MacOS]
> MacOS users should download Miniforge and run `bash Miniforge3-Darwin-arm64.sh` after navigating to the directory Miniforge was downloaded in.
  
![Miniforge Install](https://github.com/user-attachments/assets/f021af65-4cc0-429f-a8a7-b05987dbaca6)

### 3. Opening a terminal window

Open a terminal window by searching for and running the "Miniforge Prompt" program.

![Miniforge](https://github.com/user-attachments/assets/2672f854-cb62-40a2-82f9-5a70e3b7040c)

### 4. Create the Conda environment

At the terminal prompt, run the following command to create the Conda environment that will be used for the tutorial:

```sh
conda create --yes --name watertap-academy -c conda-forge python=3.11 git
```

![Conda Environment](https://github.com/user-attachments/assets/4b251ecc-596d-4398-8f20-547c2f517c3e)

### 5. Activating the Conda environment

Run the following command to activate the newly created `watertap-academy` environment:

```
conda activate watertap-academy
```

The name of the active environment should be shown at the bottom left before the prompt:

![Activate Environment](https://github.com/user-attachments/assets/4380010c-f55e-4a08-b067-ca7928d0efbc)

> [!NOTE]
> The environment will need to be reactivated every time you need to open another terminal window.

### 6. Cloning (downloading) the WaterTAP repository locally

Download ("clone") the WaterTAP Academy repository from GitHub by running the following command:
    
```
git clone https://github.com/watertap-org/watertap_academy_fall_2025
```

> [!Note]
> By default, this clone will create a folder within Users/your_username, so if you want to clone WaterTAP to a different location, you must navigate to that directory before this step.

![Git Clone](https://github.com/user-attachments/assets/324ff418-3443-418c-9a78-d2d4a3995343)

### 7. Installing the WaterTAP Python package and dependencies

Run the following commands to navigate to the watertap folder and install WaterTAP plus the dependencies needed to run the Jupyter notebook tutorials:

```
cd watertap_academy_fall_2025/watertap
pip install --editable ".[notebooks]"
```
![Install Dependencies](https://github.com/user-attachments/assets/3b8765c6-8baa-40a1-a90d-29347d0ac490)

### 8. Installing the IDAES solvers

Run the following command to install the IDAES solvers:

```
idaes get-extensions --verbose
```

![IDAES Get Extensions](https://github.com/user-attachments/assets/1334c766-10e4-40d1-8630-7f9b081f55cf)

### 9. Registering the WaterTAP Conda environment with Jupyter

Run the following command to configure Jupyter to recognize the current WaterTAP environment:

```
python -m ipykernel install --user --name watertap-academy
```

### 10. Setting a password for Jupyter

Run the following command to set a password for the Jupyter server:

```
jupyter server password
```

The password doesn't need to be highly secure, since the Jupyter server runs entirely on your local machine, cannot be accessed from the network, and will only be active for the duration of this tutorial.


### 11. Starting the Jupyter server

Run the following command to start the Jupyter server from the current directory, specifying the introductory tutorial as the starting notebook:
    
```
jupyter lab tutorials\introduction.ipynb
```

![Jupyter Password](https://github.com/user-attachments/assets/da14ec95-48b3-4b09-9dad-2cba59c1a7d1)

Depending on your system, a browser window should open up, showing a password prompt. Enter the password chosen in the previous step. After confirming, the Jupyter Lab interface should be shown.

### 12. Selecting the WaterTAP kernel to use to run the notebook

In the "Select Kernel" pop-up menu, select the `watertap-academy` entry (which corresponds to the registration command in Step 8).

![Select Kernel](https://github.com/user-attachments/assets/5c060bbf-fdef-4a9a-aff4-7b5634ebc499)

> [!NOTE]
> You might have to repeat this selection and/or ensure that the `watertap-academy` kernel is being used when launching (opening) other notebooks. The current kernel selection can be seen in the top-right corner of the notebook page.

### 13. Testing the installation

As a way to quickly test if the installation process above was successful, you can run the `introduction.ipynb` notebook automatically (i.e. not interactively). To do so, select `Kernel > Restart Kernel and Run All Cells` from the menu bar.

![Restart Kernel](https://github.com/user-attachments/assets/280b4c6d-f9c2-4818-91ee-f0f618a94fc6)

- The notebook should take a few minutes to finish running
- While running, the kernel indicator near the top-right corner will become "busy" (solid gray circle); when finished, it will switch back to the "idle" state (white with gray border)
- If there are no errors, all the cells of the notebooks should be populated with various outputs
- If there are errors, error messages (typically in red color) will be shown instead
- To "reset" the notebook to the initial empty state and run it again, select `Kernel > Restart Kernel and Run All Cells` from the menu bar