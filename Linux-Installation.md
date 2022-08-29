Credits for this guide: [JoshuaKimsey](https://github.com/JoshuaKimsey)


!!! **Note:** This guide assumes you have installed Anaconda/Miniconda already, and have it set up properly. If you have not, refer back to the original guide for links to install Miniconda on your system. You need to be able to run `conda env` commands, if you are able to do so then you're good to go.
 
**Step 1:** Create a folder/directory on your system and place this [script](https://github.com/JoshuaKimsey/Linux-StableDiffusion-Script/blob/main/linux-sd.sh) in it, named `linux-sd.sh`. This directory will be where the files for Stable Diffusion will be downloaded.

**Step 2:** Download the 1.4 AI model from HuggingFace (or another location, the original guide has some links to mirrors of the model) and place it in the same directory as the script.

**Step 3:** Make the script executable by opening the directory in your Terminal and typing `chmod +x linux-sd.sh`, or whatever you named this file as.

**Step 4:** Run the script with `./linux-sd.sh`, it will begin by cloning [hlky's Github Repo](https://github.com/hlky/stable-diffusion) to the directory the script is located in. The cloned `stable-diffusion` directory will be renamed to `ultimate-stable-diffusion` to avoid any naming confusion. 

**Step 5:** The script will pause and ask that you move/copy the downloaded 1.4 AI models to a newly created, **temporary** directory called `Models`. Press Enter once you have done so to continue.
==If you are running low on storage space, you can just move the 1.4 AI models file directly to this directory, it will not be deleted, simply moved and renamed. However my personal suggestion is to just **copy** it to the Models folder, in case you desire to delete and rebuild your Ultimate Stable Diffusion build again.==

**Step 6:** The script will then proceed to generate the Conda environment for the project. It will be created using the name `lsd` (not a mistake ;) ), which is short for `Linux Stable Diffusion`.
==If a Conda environment of this name already exists, it will ask you before deleting it. If you do not wish to continue, press `CTRL-C` to exit the program. Otherwise, press Enter to continue.==

==Building the Conda environment may take upwards of 15 minutes, depending on your network connection and system specs. This is normal, just leave it be and let it finish.==

**Step 7:** Once the Conda environment has been created successfully, GFPGAN and realESRGAN models will be downloaded and placed in their correct location automatically.

**Step 8:** Next, the script will ask the user whether they wish to launch Ultimate Stable Diffusion in Standard or Optimized mode. This enables Linux users to easily take advantage of the options hlky added to their fork for this. The differences between the two modes are as follows:
	- Standard: Faster inference time, but requires 6GB of VRAM minimum, possibly upwards of 8.
	- Optimized: Slower inference times (roughly 1/3rd the speed based on my testing), but only needs 4GB of VRAM to function.

**Step 8:** After this, the last step is the script will, at first launch, generate another script within the `ultimate-stable-diffusion` directory, which will be called via BASH in interactive mode to launch Stable Diffusion itself. This is necessary due to oddities with how Conda handles being executed from scripts. This second script launches the python file that begins to run the web gui for Ultimate Stable Diffusion.
==On first launch this process may take a bit longer, but shouldn't take as long as building the Conda environment did.==

**Step 9:** I everything has gone successfully, you should see `Running on local URL:  http://localhost:7860/` in your Terminal. Copy that and open it in your browser and you should now have access to the Gradio interface for Stable Diffusion! Generated images will be located in the `outputs` directory inside of `ultimate-stable-diffusion`. Enjoy the definitive Ultimate Stable Diffusion Experience on Linux! :)