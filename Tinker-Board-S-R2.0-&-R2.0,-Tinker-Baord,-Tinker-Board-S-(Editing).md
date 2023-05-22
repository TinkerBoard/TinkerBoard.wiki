# 1. Build image
   Build OS, Kernel & Uboot instruction

## 1.1 Android Build Instruction

   **1. Establish a build environment**
   
   Please refer to [Install Docker Engine](https://docs.docker.com/engine/install/) to install Docker engine.
   
   **2. Download the Android source**
   
   Please refer to [Installing Repo](https://source.android.com/setup/develop#installing-repo) to install the Repo Launcher and [Downloading the Source] 
  (https://source.android.com/setup/build/downloading) to understand how to download the Android source.  
   
   **3. Initiale a Repo client**  
   Run repo init to get the latest version of Repo with its most recent bug fixes. You must specify a URL for the manifest, which specifies where the 
   various repositories included in the Android source are placed within your working directory. For different projects, you must also specify the 
   manifest branch or revision with option "-b REVISION".
   
   ````
   repo init -u https://github.com/TinkerBoard-Android/manifest.git -b REVISION
   ````
   Optionally, you can also specify the initial manifest file with the option "-m NAME.xml" for the specific release for that project.

   ````
   repo init -u https://github.com/TinkerBoard-Android/manifest.git -b REVISION -m NAME.xml
   ````


&nbsp;

# 2. Flash image