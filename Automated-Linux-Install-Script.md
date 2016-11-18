This install script can be used to download the latest toolchain release, and sets up the enviornment variables.

```
echo "$(tput setaf 3)Downloading the SDK...$(tput setaf 1)"
cd ~/
wget $(curl https://api.github.com/repos/CE-Programming/toolchain/releases/latest -s| grep browser_download_url | awk '{ print $2; }' | tr -d \",) -q
echo "$(tput setaf 2)Unzipping...$(tput setaf 1)"
unzip -o -q CEdev.zip -d ~/
echo "$(tput setaf 2)Removing CEdev.zip$(tput setaf 1)"
rm CEdev.zip
echo "$(tput setaf 3)Updating Path and Creating Environment Variables..."
echo "export CEDEV=~/CEdev/" >> ~/.bashrc
echo "export PATH=$PATH:~/CEdev/bin/" >> ~/.bashrc
echo "$(tput setaf 6)$(tput bold)C SDK Installed!$(tput bold)"
```