# Docker image for MATLAB license manager (lmgrd)

This repo hosts the Dockerfile for running lmgrd. To run a container:

```shell
docker run -itd --user nobody --hostname HOSTNAME --env LMGRD_PORT=27000 --env MLM_PORT=27001 -p 27000:27000 -p 27001:27001 -v LICENSEDIR:/etc/lmgrd/licenses --mac-address MAC butui/lmgrd
```

where `HOSTNAME` is the hostname of the container, MAC is the MAC address of the container. And this Docker image use `27000` and `27001` port for `lmgrd` and `MLM` by default. You could modify these ports by setting the environment variable `LMGRD_PORT` and `MLM_PORT` without manual modify the `Dockerfile` or the license file. These values should meet the value in your license file. Your license file should contain two lines like this:

```text
SERVER lmgrd 486775754811 27000
DAEMON MLM "/lmgrd/etc/glnxa64/MLM" port=27001
```

For further explanation, refer to the [manual](https://www.mathworks.com/matlabcentral/answers/uploaded_files/5871/LicenseAdministration.pdf). `LICENSEDIR` is where you store your license manager. You could easily update the license file without rebuild the Docker image. You might need to restart the Docker container if needed.

For client who need to use this lmgrd, they could use a simple license file:

```text
SERVER 192.168.99.10 INTERNET=192.168.99.10 27000
USE_SERVER
```

## Monitoring license usage and logs

The container starts `lmgrd` with `-z` (foreground mode), so lmgrd has no debug log file and writes its log output to the container's stdout. To watch the license log, use:

```shell
docker logs CONTAINER_ID
```

If you prefer a log file inside the container, add `-l <path>` (or `-l +<path>` to append) before the other lmgrd options in the `ENTRYPOINT`, keeping `-z` so the container still runs in the foreground. The image already declares `VOLUME /usr/tmp`, and lmgrd needs a writable directory for its debug log on Linux, for example:

```dockerfile
ENTRYPOINT ["/lmgrd/etc/glnxa64/lmgrd", "-l", "/usr/tmp/debug.log", "-z", "-c", "/etc/lmgrd/licenses"]
```

To see who is using licenses, use the `lmutil` utility that ships with lmgrd in `/lmgrd/etc/glnxa64/`. From inside the container:

```shell
docker exec CONTAINER_ID /lmgrd/etc/glnxa64/lmutil lmstat -a -c /etc/lmgrd/licenses/license.lic
```

Or query the server from a client machine:

```shell
lmutil lmstat -a -c 27000@SERVER_HOSTNAME
```

The `-a` option requests a verbose listing. When nobody is signed in it still lists what is available (for example `Total of N licenses available`) with no users checked out, so an empty user list is normal. See the FlexNet `lmgrd` command-line syntax and the MathWorks "Monitor Network License Manager" guide for details.

