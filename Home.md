dnf update -y
rpm -ivh http://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-24.noarch.rpm
dnf install java-openjdk icedtea-web -y
sudo dnf install gnome-tweak-tool
yum install redshift -y
dnf install gimp -y
dnf install youtube-dl  -y
dnf install unzip -y
sudo dnf groupinstall 'Development Tools' -y
sudo dnf groupinstall 'C Development Tools and Libraries' -y
sudo dnf install gnome-tweak-tool dconf-editor -y
sudo dnf install httpd -y
sudo systemctl start httpd.service 
sudo systemctl enable httpd.service
yum install php-mysql -y
yum install R -y
sudo dnf install gstreamer1-plugins-base gstreamer1-plugins-good gstreamer1-plugins-ugly gstreamer1-plugins-bad-free gstreamer1-plugins-bad-free gstreamer1-plugins-bad-freeworld gstreamer1-plugins-bad-free-extras ffmpeg -y
dnf install vlc -y
sudo dnf install tomahawk -y
dnf -y install python3-tools
dnf -y install python-tools
cat << EOF > /etc/yum.repos.d/google-chrome.repo
[google-chrome]
name=google-chrome - \$basearch
baseurl=http://dl.google.com/linux/chrome/rpm/stable/\$basearch
enabled=1
gpgcheck=1
gpgkey=https://dl-ssl.google.com/linux/linux_signing_key.pub
EOF
dnf install google-chrome-stable -y

