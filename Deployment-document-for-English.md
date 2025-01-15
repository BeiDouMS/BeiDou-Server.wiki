## Download

You can find these files from the Release：

- BeiDou-Server-1.8.7z (Windows Server)
  
- BeiDou-Server-1.8.tar.gz (Linux Server)
  
- BeiDou-Server.1.8.to.1.8.1.7z、BeiDou-Server1.8to1.8.1.tar.gz (Server patch)
  
- BeiDou-Client-V14.7z (Client)
  
- BeiDou-Client.V14.to.V14.0.0.0.1.7z (Client path)
  
- docker pull ghcr.io/beidoums/beidou-server-all:v1.8 (Docker in GitHub repository)
  
- docker pull sleepnap/beidou-server-all (Docker in DockerHub repository)
  

Release URL: [[Releases · BeiDouMS/BeiDou-Server](https://github.com/BeiDouMS/BeiDou-Server/releases)](https://github.com/BeiDouMS/BeiDou-Server/releases)

## Server

Unzip all downloaded files, and overwrite the main file with the patch file.

### Start MySQL

If the platform is Windows, you can use my MySQL tool to do it.

[[Release 2.25.0115 · SleepNap/NapMysqlTool](https://github.com/SleepNap/NapMysqlTool/releases/tag/2.25.0115)](https://github.com/SleepNap/NapMysqlTool/releases/tag/2.25.0115)

Or download MySQL from official website.

[[MySQL :: Download MySQL Community Server (Archived Versions)](https://downloads.mysql.com/archives/community/)](https://downloads.mysql.com/archives/community/)

[[mysql-8.0.39-winx64.zip](https://downloads.mysql.com/archives/get/p/23/file/mysql-8.0.39-winx64.zip)](https://downloads.mysql.com/archives/get/p/23/file/mysql-8.0.39-winx64.zip)

### Start Server

#### change config

<img width="487" alt="2025-01-15-11-26-38-code" src="https://github.com/user-attachments/assets/26703e38-1c43-482e-87ef-20f7be8d9e98" />

#### launch

Exec launch.bat.

In the first time, BeiDou will auto create MySQL db and tables. If the log stops outputting, please be patient and wait.

![2025-01-15-11-32-11-image](https://github.com/user-attachments/assets/dd5b680b-8298-40e3-b3a0-6908c97a7c05)

#### Website

Web url: http://{your ip}:8686 .

default username: admin

default password: admin

After login, change language to English and change your admin password. Then explore on your own.

![2025-01-15-11-36-11-image](https://github.com/user-attachments/assets/978c675b-09c1-4a82-b1fb-14d01a55c5ce)

### Start Client

Overwrite all the files in the "Data" folder with those in the "EN" folder. Then exec BeiDou.exe.

![2025-01-15-11-40-16-image](https://github.com/user-attachments/assets/a33cbdca-3430-437a-92cf-dd2cbb3aa198)

### Enjoy Yourself