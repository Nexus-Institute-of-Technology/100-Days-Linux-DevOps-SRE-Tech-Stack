# Exam Question #6 - Configuring NFS+Autofs
- NFS provides the storage access. AutoFS automates the mounting and unmounting of that storage.
---
## The Exam Question:
On Node1, configure autofs to automatically mount remote user home directories with teh following requirements:
1. Install and enable the autofs service.
2. Configure automounting so that user home directories are accessed under /homes/remote
3. The remote NFS export is available from server.example.com at /exports/home. This directory continas users john and many home directories as /exports/home/john & /exports/home/mary.
4. Home directories must be mounted on demand and unmounted automatically at 60seconds of inactivity
5. the `autofs` configuration must persist acrsoos reboots.
7. Do not manually mount the filesystem.

BONUS: Configuring Node2 as an NFS Server so that Node1 is its NFS Client
Step1: Install required NFS packages:
```bash
dnf install -y nfs-utils
```
Step 2: Create the export directory
```bash
mkdir -p /exports/home
```
Step 3: Permissions
```bash
chmod 755 /exports/home
```
# Theory
# NFS and AutoFS — Introduction
## NIT Academy | RHCSA Exam Preparation

---

## 1. What is NFS?

NFS stands for Network File System.

It allows one Linux machine to share files and directories with another Linux machine over a network.

Imagine that we have two Linux virtual machines:

- **Node2 (NFS Server):** Stores the actual files and directories.
- **Node1 (NFS Client):** Accesses those files and directories remotely as if they were stored locally.

The files physically reside on Node2. Node1 accesses them through the network without needing to copy them.

Think of NFS as a centralized storage facility that multiple Linux machines can access.

### Advantages of NFS

- Centralized file storage.
- Sharing files between multiple Linux machines.
- Centralized user home directories.
- Reduced duplication of data.
- Easier backup and storage management.
- Transparent access to remote files.

---

## 2. What is AutoFS?

AutoFS is a Linux automounting service that automatically mounts a filesystem when someone attempts to access it.

It also automatically unmounts the filesystem after a configured period of inactivity, provided the filesystem is not busy.

Imagine an office with 100 employees, each having a home directory on a centralized NFS server.

Instead of keeping all 100 home directories mounted continuously, AutoFS mounts individual directories only when required.

In our RHCSA exercise, the inactivity timeout is 60 seconds.

### Advantages of AutoFS

- Automatic mounting on demand.
- Automatic unmounting of idle filesystems.
- Reduced system resource utilization.
- Reduced unnecessary network activity.
- Centralized management of mount points.
- Persistent configuration across system reboots.

---

## 3. Understanding the RHCSA Scenario

We have two Linux virtual machines:

### Node2 — NFS Server

- Hostname: server.example.com
- Stores the actual user home directories.
- Shares directories using NFS.
- Export directory: /exports/home

The following user home directories are available:

- /exports/home/john
- /exports/home/mary

### Node1 — NFS Client

- Runs the autofs service.
- Accesses remote home directories through NFS.
- Automount base directory: /homes/remote
- Inactivity timeout: 60 seconds.

Users will access their home directories using:

- /homes/remote/john
- /homes/remote/mary

### Component Reference Table

| Component | Description |
|---|---|
| Node2 | NFS Server |
| Node1 | NFS Client |
| server.example.com | NFS server hostname |
| /exports/home | Shared directory on the server |
| /homes/remote | Automount location on the client |
| john | First user's home directory |
| mary | Second user's home directory |
| autofs | Automatic mounting service |
| 60 seconds | Inactivity timeout |

---

## 4. How Does On-Demand Mounting Work?

### Stage 1 — System Idle

- Node1 is running.
- The autofs service is active.
- Neither John's nor Mary's remote home directory is mounted.
- The actual files remain on Node2.

### Stage 2 — John Accesses His Home Directory

John attempts to access:

    /homes/remote/john

The following happens automatically:

1. AutoFS detects the directory access.
2. AutoFS contacts the NFS server.
3. John's remote home directory is mounted.
4. John can access his files.
5. Mary's directory remains unmounted.

### Stage 3 — Mary Accesses Her Home Directory

Mary attempts to access:

    /homes/remote/mary

The following happens automatically:

1. AutoFS detects the directory access.
2. AutoFS contacts the NFS server.
3. Mary's remote home directory is mounted.
4. Mary can access her files.

John's and Mary's directories are mounted independently.

### Stage 4 — Inactivity Timeout

If John's directory is inactive for 60 seconds:

- The directory becomes eligible for automatic unmounting.
- AutoFS unmounts the directory when it is no longer busy.
- John's files remain safely stored on Node2.
- The directory will be mounted again when accessed.

No manual mounting or unmounting is required.

---

## 5. NFS vs. AutoFS

| Feature | NFS | AutoFS |
|---|---|---|
| Full name | Network File System | Automatic filesystem mounting service |
| Purpose | Remote file sharing | Automatic filesystem mounting |
| Location in our lab | Server and client | Client |
| Provides network file access | Yes | No, uses NFS or other filesystems |
| Mounts on demand | Not by itself | Yes |
| Automatically unmounts idle filesystems | Not by itself | Yes |
| Stores actual files | On the NFS server | No |
| Configuration persistence | Supported | Supported |
| Typical use | Centralized storage | On-demand access to storage |

---

## 6. Manual Mounting vs. Persistent Mounting vs. AutoFS

| Feature | Manual Mount | Traditional /etc/fstab Mount | AutoFS |
|---|---|---|---|
| Administrator manually mounts filesystem | Yes | Not normally | No |
| Configuration survives reboot | No | Yes | Yes |
| Normally mounted at boot | No | Yes | No |
| Mounted when accessed | No | Not by default | Yes |
| Automatically unmounted when idle | No | No | Yes |
| Suitable for on-demand home directories | Limited | Limited | Yes |

Remember that /etc/fstab can also be configured for on-demand mounting using systemd automount options. However, this RHCSA exercise specifically requires autofs.

---

## 7. RHCSA Exam Practice Question

On Node1, configure autofs to automatically mount remote user home directories with the following requirements:

1. Install and enable the autofs service.

2. Configure automounting so that user home directories are accessed under:

       /homes/remote

3. The remote NFS export is available from:

       server.example.com:/exports/home

   This directory contains the following user home directories:

       /exports/home/john
       /exports/home/mary

4. Home directories must be mounted on demand and automatically unmounted after 60 seconds of inactivity, provided they are not busy.

5. The autofs configuration must persist across system reboots.

6. Do not manually mount the filesystem.

---

## 8. Bonus Lab — Configuring Node2 as an NFS Server

In this bonus exercise, students will configure Node2 as an NFS server and Node1 as its NFS client.

### Initial Preparation

#### Step 1 — Install the required NFS packages

    dnf install -y nfs-utils

#### Step 2 — Create the export directory

    mkdir -p /exports/home

#### Step 3 — Configure directory permissions

    chmod 755 /exports/home

These are preliminary steps only. Additional NFS server configuration is required to make the directories available to Node1.

The remaining configuration will be demonstrated during the practical lab.

---

## 9. Knowledge Check

1. What does NFS stand for?
2. What is the purpose of NFS?
3. What is the difference between an NFS server and an NFS client?
4. Where are the actual files physically stored?
5. What is the purpose of AutoFS?
6. What is on-demand mounting?
7. What happens when John accesses his remote home directory?
8. Does Mary's directory need to be mounted when John accesses his directory?
9. What happens after 60 seconds of inactivity?
10. Does unmounting a filesystem delete its files?
11. What is the difference between persistent mounting and persistent configuration?
12. Why is AutoFS useful in an enterprise environment?
13. Can AutoFS mount filesystems other than NFS?
14. Why does the RHCSA question prohibit manual mounting?

---

## 10. Golden Rules for RHCSA Students
- NFS provides the storage access. AutoFS automates the mounting and unmounting of that storage.
- NFS determines what directories are shared over the network.
- AutoFS determines when and where remote directories are mounted.
- Mounting does not mean copying files.
- Unmounting does not mean deleting files.
- The actual files remain on the NFS server.
- AutoFS mounts directories on demand.
- AutoFS unmounts idle filesystems automatically when possible.
- Persistent AutoFS configuration does not mean that remote directories must remain permanently mounted.
- NFS and AutoFS are complementary technologies, not competing technologies.

---

## 11. Key Takeaway

**NFS provides remote storage access.**

**AutoFS automates the mounting and unmounting of that storage.**

NFS answers the question:

> What remote storage can I access?

AutoFS answers the question:

> When and where should that storage be mounted?

---

**NIT Academy — Linux System Administration and RHCSA Preparation**


# Exam Solution
## 1. Create a group named admins with a fixed GID of 3500
```bash
#Use help feature so that you are not confused. Option we will select will be "-g"
[root@RedhatExam ~]# groupadd -h
Usage: groupadd [options] GROUP

## 1. Exam Task Converted to a Project

Automatically mount NFS shares `public` and `private` under `/automount`; public must be read-only, private read-write, and both must unmount after 30 seconds of inactivity.

## 2. Business Scenario

NexusVentures clients need on-demand access to central documentation and a writable workspace without keeping unused network mounts permanently connected.

## 3. Learning Outcomes

Students will plan the change, record the original state, implement the configuration, explain each command, validate the result, test reboot persistence where applicable, and document rollback.

## 4. Safety and Prerequisites

- Confirm the assigned VM with `hostnamectl` and `ip -brief address`.
- Confirm `whoami` returns `root`.
- Create a Xen Orchestra snapshot before disruptive work.
Two VMs are required. Use the exact server IP and client network assigned by the instructor.

## 5. Step-by-Step Solution

## Server VM

### Step 1: Record assigned values

```bash
NFS_SERVER_IP="192.168.55.151"
CLIENT_NETWORK_CIDR="192.168.55.0/24"
```

Use instructor-assigned values.

### Step 2: Install and create shares

```bash
dnf install -y nfs-utils
mkdir -p /public /private
echo 'NexusVentures public documentation' > /public/readme.txt
echo 'NexusVentures private workspace' > /private/readme.txt
chmod 0755 /public
chmod 0777 /private
```

`0777` satisfies the exam-style “read-write for all” task. Production should use groups and tighter permissions.

### Step 3: Export securely

```bash
mkdir -p /etc/exports.d
cat > /etc/exports.d/nexusventures.exports <<EOF
/public  ${CLIENT_NETWORK_CIDR}(ro,sync,root_squash)
/private ${CLIENT_NETWORK_CIDR}(rw,sync,root_squash)
EOF
exportfs -rav
exportfs -v
```

The sample answer used `no_root_squash`; this project keeps safer `root_squash`.

### Step 4: Firewall and services

```bash
firewall-cmd --permanent --add-service=nfs
firewall-cmd --permanent --add-service=rpc-bind
firewall-cmd --permanent --add-service=mountd
firewall-cmd --reload
systemctl enable --now nfs-server
systemctl is-active nfs-server
showmount -e localhost
```

## Client VM

### Step 5: Install and prepare

```bash
dnf install -y nfs-utils autofs
mkdir -p /automount
NFS_SERVER_IP="192.168.55.151"
```

### Step 6: Create master map

```bash
mkdir -p /etc/auto.master.d
cat > /etc/auto.master.d/nexusventures.autofs <<'EOF'
/automount /etc/auto.nexusventures --timeout=30
EOF
```

### Step 7: Create indirect map

```bash
cat > /etc/auto.nexusventures <<EOF
public  -fstype=nfs,ro,sync ${NFS_SERVER_IP}:/public
private -fstype=nfs,rw,sync ${NFS_SERVER_IP}:/private
EOF
```

### Step 8: Validate maps and start

```bash
automount -m
systemctl enable --now autofs
systemctl status autofs --no-pager
```

### Step 9: Trigger mounts

```bash
findmnt -t nfs,nfs4
ls -l /automount/public
findmnt /automount/public
ls -l /automount/private
findmnt /automount/private
```

### Step 10: Test access

Public write must fail:

```bash
touch /automount/public/should-fail
```

Private write must succeed:

```bash
touch /automount/private/client-write-test
ls -l /automount/private/client-write-test
```

### Step 11: Test timeout

```bash
cd /
sleep 35
findmnt -t nfs,nfs4
```

### Step 12: Reboot client and trigger again

```bash
reboot
```

After reboot:

```bash
systemctl is-active autofs
ls /automount/public
ls /automount/private
findmnt -t nfs,nfs4
```

## 6. Required Validation

Server:

```bash
exportfs -v
systemctl is-enabled nfs-server
systemctl is-active nfs-server
firewall-cmd --list-services
```

Client:

```bash
automount -m
systemctl is-enabled autofs
systemctl is-active autofs
findmnt /automount/public
findmnt /automount/private
! touch /automount/public/deny-test
touch /automount/private/write-test
```

## 7. Evidence Students Must Submit

Submit server exports, firewall services, NFS status, AutoFS master and map files, mount evidence, failed public write, successful private write, timeout result, and reboot test.

## 8. Rollback or Cleanup

Client:

```bash
systemctl disable --now autofs
rm -f /etc/auto.master.d/nexusventures.autofs /etc/auto.nexusventures
rm -rf /automount
```

Server:

```bash
rm -f /etc/exports.d/nexusventures.exports
exportfs -rav
systemctl disable --now nfs-server
rm -rf /public /private
```

## 9. Completion Checklist

- [ ] Correct VM confirmed
- [ ] Snapshot created when required
- [ ] Original state recorded
- [ ] Configuration completed
- [ ] Validation passed
- [ ] SELinux remains enforcing
- [ ] firewalld remains enabled
- [ ] Reboot persistence tested when required
- [ ] Evidence collected
- [ ] Rollback understood

## 10. Review Questions

1. What business problem did this project solve?
2. Which command proved the configuration was active?
3. Which command proved it was persistent?
4. What could fail, and how would you roll back?
