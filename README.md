# 5-Node Hadoop High Availability Cluster with Docker

> **Reconstructed on 24 December 2026. Not yet run after reconstruction.** The original local setup was lost when the laptop was reset. Ayman will verify these files and commands on his machine before this is described as working.

This repository defines a five-container Hadoop HA lab. `docker-compose.yml` creates the Ubuntu containers; the PowerShell scripts start and stop the services inside them. The downloaded Hadoop and ZooKeeper distributions are intentionally not stored in Git.

## Layout

| Container | Services |
| --- | --- |
| `node01` | NameNode, ResourceManager, ZooKeeper server 1, JournalNode 1, ZKFC |
| `node02` | NameNode (HA peer), ResourceManager, ZooKeeper server 2, JournalNode 2, ZKFC |
| `node03` | DataNode, NodeManager, ZooKeeper server 3, JournalNode 3 |
| `node04` | DataNode, NodeManager |
| `node05` | DataNode, NodeManager |

HDFS uses a three-node Quorum Journal Manager and ZooKeeper ensemble. All five containers share the host's `shared/` folder at `/shared`.

## Pinned distributions

The existing start script expects these exact extracted directory names:

- Apache Hadoop **3.4.2**, full binary distribution: [Apache archive directory](https://archive.apache.org/dist/hadoop/common/hadoop-3.4.2/), file `hadoop-3.4.2.tar.gz`.
- Apache ZooKeeper **3.8.4**, binary distribution: [Apache archive directory](https://archive.apache.org/dist/zookeeper/zookeeper-3.8.4/), file `apache-zookeeper-3.8.4-bin.tar.gz`.

These are archived releases pinned by the scripts. Apache marks archive releases as historical and potentially unsupported. The downloaded tarballs and extracted folders are ignored by `.gitignore` and stay on your machine.

## First-time setup (Windows PowerShell)

Run these commands from PowerShell with Docker Desktop running, Docker Compose v2, Git, and `tar` available. The `.ps1` startup scripts make this repository's documented host workflow PowerShell-based.

### 1. Clone and download the distributions

```powershell
git clone https://github.com/Ayman-Kamel-Ali/hadoop-ha-docker-cluster.git
Set-Location hadoop-ha-docker-cluster

Invoke-WebRequest -Uri "https://archive.apache.org/dist/hadoop/common/hadoop-3.4.2/hadoop-3.4.2.tar.gz" -OutFile "shared/hadoop-3.4.2.tar.gz"
Invoke-WebRequest -Uri "https://archive.apache.org/dist/zookeeper/zookeeper-3.8.4/apache-zookeeper-3.8.4-bin.tar.gz" -OutFile "shared/apache-zookeeper-3.8.4-bin.tar.gz"

tar -xzf shared/hadoop-3.4.2.tar.gz -C shared
tar -xzf shared/apache-zookeeper-3.8.4-bin.tar.gz -C shared
```

The resulting paths must be `shared/hadoop-3.4.2` and `shared/apache-zookeeper-3.8.4-bin`, because `start-cluster.ps1` invokes binaries there.

### 2. Create the five containers and initialize their packages

```powershell
docker compose up -d

$nodes = @("node01", "node02", "node03", "node04", "node05")
foreach ($node in $nodes) {
    docker exec -u root $node bash /shared/init-cluster.sh
}
```

`init-cluster.sh` installs OpenJDK 11 and SSH, creates a shared passwordless SSH key if one is absent, and starts the SSH daemon in each container.

Copy the checked-in configuration into the locations Hadoop and ZooKeeper read by default:

```powershell
foreach ($node in $nodes) {
    docker exec -u root $node bash -c 'cp /shared/*.xml /shared/hadoop-3.4.2/etc/hadoop/ && cp /shared/workers /shared/hadoop-3.4.2/etc/hadoop/workers && cp /shared/zoo.cfg /shared/apache-zookeeper-3.8.4-bin/conf/zoo.cfg'
}
```

Set Hadoop's `JAVA_HOME` using the Java installed by `init-cluster.sh`. The Hadoop directory is shared, so do this once:

```powershell
docker exec -u root node01 bash -c 'JAVA_HOME="$(dirname "$(dirname "$(readlink -f "$(command -v java)")")")"; echo "export JAVA_HOME=$JAVA_HOME" >> /shared/hadoop-3.4.2/etc/hadoop/hadoop-env.sh'
```

The configured HDFS fencing method uses SSH and `fuser`. Install `psmisc` on the two NameNode containers, and add their SSH host keys to each other's known-hosts file:

```powershell
foreach ($node in @("node01", "node02")) {
    docker exec -u root $node apt-get install -y psmisc
    docker exec -u root $node bash -c 'ssh-keyscan -H node01 node02 > /root/.ssh/known_hosts'
}

docker exec -u root node01 ssh -o BatchMode=yes node02 hostname
docker exec -u root node02 ssh -o BatchMode=yes node01 hostname
```

Both SSH checks should print the remote container hostname. Do not continue to the HA bootstrap if either check fails.

### 3. Create ZooKeeper's data directory and server IDs

Each ZooKeeper server reads its numeric ID from `myid` in the configured data directory. The matching ID files are checked in under `shared/myid-node01`, `shared/myid-node02`, and `shared/myid-node03`.

```powershell
docker exec -u root node01 bash -c 'mkdir -p /hadoop/zookeeper && cp /shared/myid-node01 /hadoop/zookeeper/myid && touch /hadoop/zookeeper/initialize'
docker exec -u root node02 bash -c 'mkdir -p /hadoop/zookeeper && cp /shared/myid-node02 /hadoop/zookeeper/myid && touch /hadoop/zookeeper/initialize'
docker exec -u root node03 bash -c 'mkdir -p /hadoop/zookeeper && cp /shared/myid-node03 /hadoop/zookeeper/myid && touch /hadoop/zookeeper/initialize'
```

The `initialize` marker indicates that these are new, empty ZooKeeper data directories.

### 4. Start ZooKeeper and JournalNodes, then initialize HDFS HA

```powershell
foreach ($node in @("node01", "node02", "node03")) {
    docker exec -u root $node bash /shared/apache-zookeeper-3.8.4-bin/bin/zkServer.sh start
    docker exec -u root $node /shared/hadoop-3.4.2/bin/hdfs --daemon start journalnode
}

docker exec -u root node01 /shared/hadoop-3.4.2/bin/hdfs namenode -format -nonInteractive
docker exec -u root node02 /shared/hadoop-3.4.2/bin/hdfs namenode -bootstrapStandby -nonInteractive
docker exec -u root node01 /shared/hadoop-3.4.2/bin/hdfs zkfc -formatZK
```

Only format the NameNode and ZooKeeper state when creating a new cluster. Formatting existing data can destroy it.

### 5. Start the remaining Hadoop and YARN services

These are the daemon commands used by `start-cluster.ps1`, after the ZooKeeper servers and JournalNodes have already been started for the initial bootstrap:

```powershell
foreach ($node in @("node01", "node02")) {
    docker exec -u root $node /shared/hadoop-3.4.2/bin/hdfs --daemon start namenode
    docker exec -u root $node /shared/hadoop-3.4.2/bin/hdfs --daemon start zkfc
    docker exec -u root $node /shared/hadoop-3.4.2/bin/yarn --daemon start resourcemanager
}

foreach ($node in @("node03", "node04", "node05")) {
    docker exec -u root $node /shared/hadoop-3.4.2/bin/hdfs --daemon start datanode
    docker exec -u root $node /shared/hadoop-3.4.2/bin/yarn --daemon start nodemanager
}
```

## Check health and failover

Check the ZooKeeper ensemble, HDFS NameNode states, and live DataNodes:

```powershell
foreach ($node in @("node01", "node02", "node03")) {
    docker exec -u root $node bash /shared/apache-zookeeper-3.8.4-bin/bin/zkServer.sh status
}

docker exec -u root node01 /shared/hadoop-3.4.2/bin/hdfs haadmin -getAllServiceState
docker exec -u root node01 /shared/hadoop-3.4.2/bin/hdfs dfsadmin -report
```

The ZooKeeper status output should show one leader and two followers. HDFS should show exactly one NameNode `active` and the other `standby`; the DataNode report should list three live DataNodes.

First check which NameNode is currently `active` with `-getAllServiceState`. Use the command with the active ID first and the standby ID second. For example, if `nn1` is active:

```powershell
docker exec -u root node01 /shared/hadoop-3.4.2/bin/hdfs haadmin -failover nn1 nn2
```

If `nn2` is active instead, reverse the IDs:

```powershell
docker exec -u root node01 /shared/hadoop-3.4.2/bin/hdfs haadmin -failover nn2 nn1
```

Check the states again with `-getAllServiceState`. On success, the second ID in the command is now `active` and the first is `standby`. The Compose file maps the NameNode web UIs to `http://localhost:9871` and `http://localhost:9872`, and the ResourceManager web UIs to `http://localhost:8081` and `http://localhost:8082`.

## Later start and stop

After the first-time bootstrap, use the existing PowerShell scripts:

```powershell
.\stop-cluster.ps1
.\start-cluster.ps1
```

Keep the containers if you want to keep their HDFS, JournalNode, and ZooKeeper data. The Compose file does not mount those data directories as persistent host volumes.

## References

- [Apache Hadoop 3.4.2: HDFS High Availability with QJM](https://hadoop.apache.org/docs/r3.4.2/hadoop-project-dist/hadoop-hdfs/HDFSHighAvailabilityWithQJM.html)
- [Apache Hadoop 3.4.2: HDFS Commands](https://hadoop.apache.org/docs/r3.4.2/hadoop-project-dist/hadoop-hdfs/HDFSCommands.html)
- [Apache ZooKeeper 3.8.4: Administrator's Guide](https://zookeeper.apache.org/doc/r3.8.4/zookeeperAdmin.html)
