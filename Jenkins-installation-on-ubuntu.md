sudo apt update
sudo apt install openjdk-8-jdk

wget -q -O - http://pkg.jenkins-ci.org/debian/jenkins-ci.org.key | sudo apt-key add -

sudo sh -c 'echo deb http://pkg.jenkins-ci.org/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'

sudo apt update

sudo apt install jenkins

sudo systemctl start jenkins

sudo systemctl enable jenkins

sudo systemctl status jenkins


sudo ufw allow 8080

sudo ufw status

sudo ufw allow OpenSSH

sudo ufw enable

sudo cat /var/lib/jenkins/secrets/initialAdminPassword