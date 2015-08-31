Now that we have a Photon RPM-OSTree server up and running (if not, see how to [[install|RPM-OSTree:-Installing-a-server]] one), we will learn how to provide the desired set of packages as input and instruct rpm-ostree to compose a filetree, that will result in creation (or update) of an OSTree repo.   
The simplest way to explain is to take a look at the files installed by the Photon RPM-OSTree server during setup.
```
root [ ~ ]# cd /srv/rpm-ostree/
root [ /srv/rpm-ostree ]# ls -l
total 16
-rw-r--r-- 1 root root 7356 Aug 28 19:06 ostree-httpd.conf
-rw-r--r-- 1 root root 1085 Aug 28 19:06 photon-base.json
lrwxrwxrwx 1 root root   28 Aug 28 19:06 photon-ostree.repo -> /etc/yum.repos.d/photon.repo
drwxr-xr-x 7 root root 4096 Aug 20 22:27 repo
```
### 7.1 JSON configuration file
How can we tell rpm-ostree what packages we want to include, where to get them from and how to compose the filetree? We pass this configuration into a JSON file. Let's take a look at photon-base.json used by the Photon OS team.  
```root [ /srv/rpm-ostree ]# cat photon-base.json 
{
    "comment": "Photon Minimal OSTree",

    "osname": "photon",

    "ref": "photon/tp2/x86_64/minimal",

    "automatic_version_prefix": "1.0_tp2_minimal",

    "repos": ["photon"],

    "selinux": false,

    "initramfs-args": ["--no-hostonly"],

    "bootstrap_packages": ["filesystem"],

    "packages": ["glibc", "zlib", "binutils", "gmp", "mpfr", "libgcc", "libstdc++","libgomp",
                "pkg-config", "ncurses", "bash", "bzip2", "cracklib", "cracklib-dicts", "shadow",
                "procps-ng", "iana-etc", "readline", "coreutils", "bc", "libtool", "inetutils",
                "findutils", "xz", "grub2", "iproute2", "util-linux", "linux",
                "attr", "libcap", "kmod", "expat", "dbus", "file",
                "sed", "grep", "cpio", "gzip",
                "openssl", "ca-certificates", "curl",
                "systemd",
                "openssh", "iptables",
                "photon-release",
                "vim", "tdnf",
                "docker","bridge-utils",
                "dracut", "dracut-tools", "rpm-ostree", "nss-altfiles", "which"]
}
``` 
There are some mandatory settings, some optional. I'm only going to explain the most important ones.  

 

### 7.1 RPMS repo
How do we tell RPM-OSTree where to get the packages that we want? Well, it uses as input the packages stored in an RPMS repository, in the same format used by yum.  photon-ostree.repo is in fact a soft link to photon.repo configuration file that points to an online repository on bintray maintained by the VMware Photon OS team.  



### 7.3 Starting a fresh repo  

### 7.4 Branching  

### 7.5 Versionning  

### 7.6 Package addition, removal, upgrade  

### 7.5 Composing trees  

### 7.6 Filetree checkout  

[[Back to main page|Photon-RPM-OSTree:-a-simple-guide]] | [[Previous page|RPM-OSTree:-Installing-a-host-against-a-custom-server-repo]] 