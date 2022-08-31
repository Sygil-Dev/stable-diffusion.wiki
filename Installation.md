# Easy Installer for Windows
You will need administrator privileges for installing Miniconda and the setup script.

1. Download and extract this repo.
2. Download the model checkpoint. (e.g. from huggingface)
3. Place the model into 'models\ldm\stable-diffusion-v1' and rename it to 'model.ckpt'.
4. Download and install [Miniconda 3](https://docs.conda.io/en/latest/miniconda.html), [Miniconda3 Windows 64-bit](https://repo.anaconda.com/miniconda/Miniconda3-latest-Windows-x86_64.exe), or [Miniconda3 Windows 32-bit](https://repo.anaconda.com/miniconda/Miniconda3-latest-Windows-x86.exe)
### Make sure you install Miniconda **for all users.**
5. Double click **webui.cmd** or _webuildm.cmd_

### **webui.cmd** or _webuildm.cmd_? How I know?
* If you followed the _external guide_ that references this repo you will have been told to open the _environment.yaml_ file and change the name from _ldm_ to **ldo**
* This is to help avoid **conflicts** with any existing _stable-diffusion_ environments you may have
* **webui.cmd** is set up for an environment called **ldo**
* _webuildm.cmd_ is set up for an environment called _ldm_ (the same as what the _environment.yaml_ is called originally)
* If your environment is called **ldo** double click **webui.cmd**
* If your environment is called _ldm_ double click _webuildm.cmd_

After installation has completed, you can open webui.cmd*

NOTE: These instructions still need improving