Get up and running with Flamenco Manager on Azure in less than 20 minutes

* **Blender Cloud project setup**
   * Create a free  [Blender ID account](https://id.blender.org/) 
   * Create an account on  [Blender Cloud](https://cloud.blender.org/)  using Blender ID and purchase a subscription
  * Create a new project and give it a name
  * Edit the project settings and set the project up for Flamenco
  * VIDEO:  [https://youtu.be/HxDbp7mWnO8](https://youtu.be/HxDbp7mWnO8) 

* **Flamenco Azure Manager Setup**
	* Create an account on the Azure portal, and connect a payment method
	* Install  [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli-apt?view=azure-cli-latest)  (and optionally  [Azure Batch Explorer](https://azure.github.io/BatchExplorer/) )
	* Run az login in a terminal and log in via your browser
	* Make sure you have an SSH key pair available. The private key should be loaded into the SSH Agent. Run ssh-add -L to check, or run ssh-add $HOME/.ssh/id_rsa to add it
	* Download the  [Flamenco Deploy Azure](https://gitlab.com/blender-institute/flamenco-deploy-azure/-/releases)  tool for your OS
	* Run ./flamenco-deploy-azure. You will be prompted for the name of the resource group you want to create, plus a few other names
	* When selecting the Azure region, pick a region that is close to your area to maximize data transfer speed
	* Once the flamenco-deploy-azure command has executed, visit the URL provided in the terminal and complete the setup of Flamenco Manager by connecting it to the Blender Cloud Project
	* Make sure you press the “Restart Manager” button once the configuration is complete
	* VIDEO:  [https://youtu.be/kokiPSCrJLU](https://youtu.be/kokiPSCrJLU) 

* **Blender Setup**
	* Download and install Blender ( [2.79](https://www.blender.org/download/)  or  [2.80](https://builder.blender.org/download/) )
	* Download the  [Blender Cloud add-on](https://cloud.blender.org/services) 
	* Launch Blender, enable the Blender ID add-on and login with your Blender ID
	* Install the Blender Cloud add-on and enable it
	* Set up the Blender Cloud add-on by loading the project you created on Blender Cloud, and locate your local project files
	* Load the Flamenco Manager, select the Flamenco Azure Manager previously linked with the project and set up:
		* Job Storage: shaman://{VM name}.{location}.cloudapp.azure.com/ (you can copy this from the Flamenco Manager page)
		* Job Output: /mnt/flamenco-output/render
	* VIDEO:  [https://youtu.be/kSkpaZhrWS0](https://youtu.be/kSkpaZhrWS0) 

* **Create a Flamenco Job**
	* Load a project file in Blender, check the render settings in the Flamenco panel and press the render on Flamenco button

* **Retrieve files from Azure Files**
	* You can access the rendered files via ssh flamencoadmin@{VM name}.{location}.cloudapp.azure.com or by using an SFTP client. They will be located in /mnt/flamenco-output/render 