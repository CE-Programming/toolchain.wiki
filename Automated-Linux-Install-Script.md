**The script is currently not compatible with some systems, I am working on that and I will update soon.**

This install script can be used to download the latest toolchain release and set up the environment variables.  
It will append the environment variables to .bashrc if no other CEdev folder is found in your home directory. If CEdev is found, it will just update the toolchain. :smile: 

```bash
cd ~/
if [ ! -d "CEdev" ]; then
	echo "$(tput setaf 2)Checking for CEdev Directory... Didn't find it."
	echo "$(tput setaf 3)Updating Path and Creating Environment Variables..."
	echo "export CEDEV=~/CEdev/" >> ~/.bashrc
	echo "export PATH=$PATH:~/CEdev/bin/" >> ~/.bashrc
else
	echo "$(tput setaf 2)Checking for CEdev Directory... Found it."
fi
echo "$(tput setaf 3)Downloading the SDK...$(tput setaf 1)"
wget $(curl https://api.github.com/repos/CE-Programming/toolchain/releases/latest -s| grep browser_download_url | awk '{ print $2; }' | tr -d \",) -q
echo "$(tput setaf 2)Unzipping...$(tput setaf 1)"
unzip -o -q CEdev.zip -d ~/
echo "$(tput setaf 2)Removing CEdev.zip$(tput setaf 1)"
rm CEdev.zip
echo "$(tput setaf 6)$(tput bold)C SDK Installed!$(tput bold)"
```