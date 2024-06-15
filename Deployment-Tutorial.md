# 1Panel One-Click Deployment

Go to Application Store -> Utility Tools -> FileCodeBox
![img_6.png](https://github.com/vastsa/FileCodeBox/blob/master/.github/images/img_6.png?raw=true)
**Update:** Container -> Select -> More -> Edit -> Force Pull Image -> Confirm

# BaoTa Application Store One-Click Deployment

Current version is 1.6
![img](https://img.065065.xyz/file/966c5239926f46e03bd91.png)

# Docker One-Click Deployment

## Version 2.0, under improvement

Default information

Backend address: `/#/admin`

Admin password: `FileCodeBox2023`

*Supports AMD & ARM*

**One-Click Installation**

```bash
docker run -d --restart=always -p 12345:12345 -v /opt/FileCodeBox/:/app/data --name filecodebox lanol/filecodebox:beta
```

**One-Click Update**

```bash
docker pull lanol/filecodebox:beta && docker stop filecodebox && docker rm filecodebox && docker run -d --restart=always -p 12345:12345 -v /opt/FileCodeBox/:/app/data --name filecodebox lanol/filecodebox:beta
```

## Version 1.6 for AMD

```bash
docker run -d --restart=always -p 12345:12345 -v /opt/FileCodeBox/:/app/data --name filecodebox lanol/filecodebox:latest
```

## Version 1.6 for ARM

```bash
docker run -d --restart=always -p 12345:12345 -v /opt/FileCodeBox/:/app/data --name filecodebox lanol/filecodebox:arm
```

## Update Method

```bash
// Update container
docker pull lanol/filecodebox:beta
// Stop and remove container
docker stop filecodebox && docker rm filecodebox
// Re-run container
docker run -d --restart=always -p 12345:12345 -v /opt/FileCodeBox/:/app/data --name filecodebox lanol/filecodebox:latest
```

## Version 1.6 Notes

This version has significant changes. If you encounter problems, try clearing the /opt/FileCodeBox directory and feel free to report any issues. **Note:** For first-time installation, check Docker logs to get the initial password and backend address. Refer to the command below:

```bash
docker logs filecodebox
```

**Local File List in Backend**: To display, move server files to the /opt/FileCodeBox/data/locals directory.

## Configuration File (For versions 1.7 and below)

To modify the configuration, save the following content as a `.env` file and place it in the `/opt/FileCodeBox/` directory, then restart the container.
If not using Docker, create a `data` folder in the project directory and create the `.env` file within that folder.

```dotenv
# Port
PORT=12345
# Sqlite database file
DATABASE_URL=sqlite+aiosqlite:///database.db
# Static files directory
DATA_ROOT=./static
# Static files URL
STATIC_URL=/static
# Enable upload
ENABLE_UPLOAD=True
# Error count
ERROR_COUNT=5
# Error limit in minutes
ERROR_MINUTE=10
# Upload count
UPLOAD_COUNT=60
# Upload limit in minutes
UPLOAD_MINUTE=1
# Interval to delete expired files (minutes)
DELETE_EXPIRE_FILES_INTERVAL=10
# Admin address
ADMIN_ADDRESS=admin
# Admin password
ADMIN_PASSWORD=admin
# File size limit, default 10MB
FILE_SIZE_LIMIT=10
# Website title
TITLE=文件快递柜
# Website description
DESCRIPTION=FileCodeBox, 文件快递柜, 密码传送箱, 匿名密码分享文本, 文件, 图片, 视频, 音频, 压缩包等文件
# Website keywords
KEYWORDS=FileCodeBox, 文件快递柜, 密码传送箱, 匿名密码分享文本, 文件, 图片, 视频, 音频, 压缩包等文件
# Storage engine
STORAGE_ENGINE=filesystem
# Parameters for Aliyun OSS if used:
# Aliyun account AccessKey
KeyId=Your Aliyun Account AccessKey
# Aliyun account AccessKeySecret
KeySecret=Your Aliyun Account AccessKeySecret
# Region node of Aliyun OSS Bucket
OSS_ENDPOINT=Node of the Aliyun OSS Bucket
# BucketName of Aliyun OSS Bucket
BUCKET_NAME=Your Aliyun OSS Bucket Name
```