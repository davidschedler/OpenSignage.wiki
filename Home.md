Welcome to the OpenSignage wiki!

# 1. OpenSignage - FTP Server modifications

### 1.1. install lighttpd
`sudo apt-get install lighttpd`

`sudo systemctl stop lighttpd`

`echo 'dir-listing.activate = "enable"' | sudo tee -a /etc/lighttpd/lighttpd.conf`

`sudo ln -s /var/www/html/content_uploaded ~/OpenSignage/content_uploaded`

`sudo systemctl start lighttpd`

### 1.2. put LD_LIBARARY_PATH into bashrc (location of CMS-LIBS)

### 1.3. ftp server

`sudo apt -y install vsftpd`

`sudo service vsftpd stop`

link www path to CMS content path


# 2. OpenSignage - Raspberry Pi 4 OS modifications

### 2.1. create cms-service at /etc/systemd/system/opensignage.service

[Unit]

Description=opensigange

After=graphical.target


[Service]

Type=simple

WorkingDirectory=/opt/opensignage/cms   #(location of application)

ExecStart=/opt/opensignage/cms/cms      #(location of application)

Restart=always

User=pi

Group=pi

RestartSec=3

[Install]

WantedBy=default.target


### 2.2. Setup service
`sudo chmod +x /etc/systemd/system/opensignage.service`

`sudo systemctl start opensignage.service`


### 2.3. disable desktop features
`sudo apt-get install x11-xserver-utils` (disable screenserver via gui, dont forget to disable curser and task-menu)








