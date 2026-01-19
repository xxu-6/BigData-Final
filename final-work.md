# 大数据期末作业 
[toc]
## 1 hadoop集群环境搭建
### 1.1 相关概念 
* NameCode: 名字节点。属于HDFS,保存的是目录结构（目录的树形结构，目录名，文件名），文件对应数据块，在dataNode的存储位置,log文件等 
* ResourceManger:集群的总的资源管理器，管理所有节点资源，包括存储资源和计算资源等
* DataNode:用于存储文件的数据块，此节点一般要配置NodeManager
* NodeManager:管理本节点的资源，包括本节点的存储资源和计算机资源等
### 1.2 节点功能规划
* 我们集群由三个节点构成
* master节点:部署NameNode和ResourceManager，先不部署DataNode和NodeManagr，验证基本概念后，在正式使用HDFS前，再部署DataNode和NodeManager。最终的结果至本节点部署了：NameCode和ResourceManager，DataNode和NodeManager
* 另两个节点：都只部署DataNode和NodeManager
### 1.3 节点准备
需要三个虚拟机,分别是master，slave0，slave1 
#### 1.3.1 网络配置
1) 固定ip地址
    (1) 网络规划
      * 当前网络结构：使用NAT模式
        子网：192.168.41.0
        子网掩码：255.255.255.0
        网关：192.168.41.2
        Vmware自动建立一个与主机的通信网路，占用192.168.41.1
        这样可用主机数量是252个
        DHCP的ip范围：192.168.41.128～192.168.41.254
        一般情况下（非原则问题），固定ip会避免使用DHCP的ip范围
      * 网络规则：
        master：192.168.41.10
        slave0：192.168.41.11
        salve1：192.168.41.12  

    (2) master节点网络配置：
       ![alt text](images/image.png)
        验证： 
       ![alt text](images/image-1.png)  

    (3) slave0 节点网络配置:
    进入/etc/netplan目录：
    ![alt text](images/image-2.png) 
    编辑当前文件：
    ```sh
      sudo vim 50-cloud-init.yaml 
    ```
    先备份此配置文件：
    ![alt text](images/image-3.png)
    将内容改为：
    ```yaml
    network:
      version: 2
      #renderer: networkd
      ethernets:
         ens33:  # 替换为你的接口名
            dhcp4: no  # 关闭 IPv4 DHCP
            addresses: [192.168.41.11/24]  # 静态 IP 及子网掩码
            routes:
               - to: default
                 via: 192.168.41.2  # 网关地址
            nameservers:
               addresses: [172.16.3.8, 8.8.8.8, 114.114.114.114]  # DNS 服务器
    ```
    ![alt text](images/image-4.png)
    保存退出，使配置生效，命令：
    ```sh
    sudo netplan apply
    ```
    ![alt text](images/image-5.png) 
    因为改变了终端地址，当前终端失效了，需要重新远程登陆，用新的ip
    ![alt text](images/image-6.png)
    （4）slave1 节点网络配置
    过程同slave0,网络配置文件内容是：
    ```
    network:
      version: 2
      #renderer: networkd
      ethernets:
         ens33:  # 替换为你的接口名
            dhcp4: no  # 关闭 IPv4 DHCP
            addresses: [192.168.41.12/24]  # 静态 IP 及子网掩码
            routes:
               - to: default
                 via: 192.168.41.2  # 网关地址
            nameservers:
               addresses: [172.16.3.8, 8.8.8.8, 114.114.114.114]  # DNS 服务器
    ```
    ![alt text](images/image-7.png)
#### 1.3.2 使所有节点有相同的用户
当前master上有用户bigdata，其他节点没有，在另两个节点上添加用户bigdata，并赋予用户root权限。
(1)slave0 上添加bigdata 
添加用户命令：
```sh
sudo adduser bigdata
```
![alt text](images/image-8.png)
赋予用户root权限：
```sh
sudo usermod -aG sudo bigdata
```
![alt text](images/image-9.png)
验证：切换到bigdata的用户
![alt text](images/image-10.png)
(2)slave1上添加bigdata
与slave0相同
验证：![alt text](images/image-11.png)  
### 1.4 修改计算机名 
hadoop要求计算机名与域名要相同。我们计划使用计算机名： master，slave0,slave1,
修改方式是改变etc/hostname的内容  
* master节点不需要修改
* slave0 
  ![alt text](images/image-12.png)  
  ![alt text](images/image-13.png)
* slave1 与slave0 一样 
  ![alt text](images/image-14.png)  
### 1.5 时钟同步
所有的集群都需要所有节点时钟同步 
当前使用的虚拟机，三个虚拟机读取的都是主版上的时钟，所以时钟一定是同步的。
如果不是虚拟机，考虑两种情况：
* 每个节点连接了广域网，linux会自动连接时间服务器，从而时钟是同步的
* 没有连接广域网： 需要自己设置时间服务  
### 1.6 关闭节点的安全策略
ubuntu主要是关闭防火墙，操作步骤：
* 检查防火墙状态
  命令:
  ```sh
  sudo systemctl status ufw
  ```  
  ![alt text](images/image-15.png)  
* 如果防火墙是打开的，关闭防火墙
  ```sh
  sudo systemctl stop ufw
  ```
* disable 防火墙
  ```sh
  sudo systemctl disable ufw
  ```
#### 1.6.1 master  
![alt text](images/image-16.png)  
#### 1.6.1 slave0  
![alt text](images/image-17.png)  
#### 1.6.2 slave1  
![alt text](images/image-18.png)  
### 1.7 域名解析设置
  hadoop要求计算机名与域名要相同
  设置方法，编辑hosts文件，写入我们的域名，并删除有冲突的域名，hosts文件在ubuntu中的路径是： /etc/host
  所有节点与集群相关的域名解析内容要全部相同。
  当前有三个节点，域名解析内容：
  ```sh
  192.168.41.10 master
  192.168.41.11 slave0
  192.168.41.12 slave1
  ```  
  #### 1.7.1 master  
  ![alt text](images/image-19.png)  
  测试：![alt text](images/image-20.png)  
  #### 1.7.2 slave0  
  ![alt text](images/image-21.png)  
  测试：  
  ![alt text](images/image-22.png)  
  #### 1.7.3 slave1  
  ![alt text](images/image-23.png)  
  测试:  
  ![alt text](images/image-24.png)  
### 1.8 ssh免密
使用域名作为所有节点的ssh免密
过程：
* 生成密钥对
  命令：
  ```sh
  ssh-keygen -t rsa
  ```
  因为传递公钥时使用命令方式，生成过程尽量全部默认。
* 传递公钥到所有节点（注意：包括自己）
  命令：
  ```sh
  ssh-copy-id 域名
  ```
  如果集群仅仅作为hadoop集群使用，可以清理ssh密钥，清理方法是删除.ssh  
  ![alt text](images/image-25.png)  
#### 1.8.1 master  
  * 生成密钥对  
    ![alt text](images/image-26.png)  
  * 传递公钥到所有节点  
    ![alt text](images/image-27.png)  
    ![alt text](images/image-28.png)  
    ![alt text](images/image-29.png)  
  * 测试：  
    ![alt text](images/image-30.png)  
#### 1.8.2 slave0
  与master操作过程相同，仅在slave0上操作
  ![alt text](images/image-31.png)
  ![alt text](images/image-32.png)
  ![alt text](images/image-33.png)
#### 1.8.2 slave1
  与master操作过程相同，仅在slave1上操作
  ![alt text](images/image-34.png)
  ![alt text](images/image-35.png)
  ![alt text](images/image-36.png)
## 2 hadoop集群配置文件
### 2.1 有哪些配置文件
* readOnly(hard code configuration ): core-default.xml, hdfs-default.xml, yarn-default.xml and mapred-default.xml
* 用户配置文件：etc/hadoop/core-site.xml, etc/hadoop/hdfs-site.xml, etc/hadoop/yarn-site.xml and etc/hadoop/mapred-site.xml
* 环境配置文件：hadoop-env.sh 或者使用yarn-env.sh和mapred-env.sh
* 配置内容优先级: 对于xml类型的配置文件：site文件内容的优先级>readOnly文件对应内容的优先级，对于环境配置文件，分文件内容优先级>总文件内容优先级，对于当前文件yarn-env.sh和mapred-env.sh内容的优先级>hadoop-env.sh
### 2.2 建立配置文件项目
用vscode作为编译器，因为vscode有文件目录管理功能，建立一个目录作为项目，建立目录树管理相应文件。
![alt text](images/image-37.png)
### 2.3 hadoop-env.sh
需要配置内容：
```sh
export JAVA_HOME=/home/bigdata/software/jre1.8.0_461
export HADOOP_PID_DIR=/home/bigdata/HADOOPDATA/HADOOP_PID_DIR
export HADOOP_LOG_DIR=/home/bigdata/HADOOPDATA/HADOOP_LOG_DIR
```
![alt text](images/image-38.png)
### 2.4 core-site.xml
fs.defaultFS的默认配置：
![alt text](images/image-39.png)
配置的是本地文件系统，需要改成hdfs文件系统
io.file.buffer.size的默认配置：
![alt text](images/image-40.png)
是4k，当前实验中使用的文件数据比较小，所以不修改了。
这样core-site.xml 需要设置：
```xml
<property>
  <name>fs.defaultFS</name>
  <value>hdfs://master:9000</value>
</property>
```
![alt text](images/image-41.png)
### 2.5 hdfs-site.xml 
根据文档，分析需要配置的项：
* dfs.namenode.name.dir: 查看默认配置:
  ![alt text](images/image-42.png)
默认配置是file://${hadoop.tmp.dir}/dfs/name，引用了{hadoop.tmp.dir}的定义，而{hadoop.tmp.dir}的定义在core-site.xml，定义是/tmp/hadoop-${user.name}，这个定义不在家目录下，很有可能有写权限问题，所以需要修改。查看{hadoop.tmp.dir}的引用范围：
![alt text](images/image-43.png)
涉及到了所有的配置文件，这样只能在core-site.xml中进行配置
* dfs.blocksize:查看默认配置:
  ![alt text](images/image-44.png)
默认配置是128M，因为我们实验过程中文件都比较小，为了减少存储空间浪费，需要较小的文件块设置，所以就不改了
* dfs.namenode.handler.count: 查看默认配置:
  ![alt text](images/image-45.png)
默认是10，不用修改了
* dfs.datanode.data.dir: 查看默认配置：
![alt text](images/image-46.png)
同dfs.namenode.name.dir类似，也是引用了{hadoop.tmp.dir}的定义。
* 总结：需要配置dfs.namenode.name.dir,dfs.datanode.data.dir,但是这两项都引用了{hadoop.tmp.dir}的定义，所以需要在core-site.xml中进行配置，当前情况hdfs-site.xml没有配置内容。
```xml
<property>
  <name>hadoop.tmp.dir</name>
  <value>/home/bigdata/HADOOPDATA</value>
  <description>A base for other temporary directories.</description>
</property>
```
![alt text](images/image-47.png)
### 2.6 yarn-site.xml
分析配置项:
* yarn.acl.enable:默认是false,不修改
* yarn.log-aggregation-enable：默认是false,不修改
* yarn.resourcemanager.addres，yarn.resourcemanager.scheduler.address，yarn.resourcemanager.resource-tracker.address，yarn.resourcemanager.admin.address，yarn.resourcemanager.webapp.address：都引用了yarn.resourcemanager.hostname，保持默认
* yarn.resourcemanager.hostname 默认是0.0.0.0,适配任意节点的ip地址，必改为master
![alt text](images/image-48.png)  
* yarn.resourcemanager.scheduler.class： 默认  
![alt text](images/image-49.png)  
默认配置就是推荐配置，不需要修改了  
* yarn.nodemanager.local-dirs  
  ![alt text](images/image-50.png)  
引用{hadoop.tmp.dir}的定义，不需要配置
* yarn.nodemanager.log-dirs：查看默认配置： 
  ![alt text](images/image-51.png)  
  引用{yarn.log.dir}，查找定义：在配置文件中没有定义，需要定义
* yarn.nodemanager.aux-services：查看默认配置：  
  ![alt text](images/image-52.png)  
配置为空，需要配置
* 总结： 需要配置的项目：yarn.resourcemanager.hostname，yarn.nodemanager.log-dirs（建议用定义{yarn.log.dir}来配置），yarn.nodemanager.aux-services
 ```xml
  <property>
    <description>The hostname of the RM.</description>
    <name>yarn.resourcemanager.hostname</name>
    <value>master</value>
  </property>    
  <property>
  <name>yarn.log.dir</name>
  <value>${hadoop.tmp.dir}/yarnlogdir</value>
</property>
  <property>
    <name>yarn.nodemanager.aux-services</name>
    <value>mapreduce_shuffle</value>
  </property>
 ```  
### 2.7 mapred-site.xml
分析项目项：
* mapreduce.framework.name 查看默认配置：  
  ![alt text](images/image-53.png)  
默认是local，需要配置为yarn
* mapreduce.jobhistory.address 查看默认配置:  
  ![alt text](images/image-54.png)  
默认ip是0.0.0.0,匹配任意ip地址，这样会在所以节点上运行mapreduce.jobhistory.sevice,这样显然是不合适的，需要指定集群中的节点，我们指定master，需要修改。注意关联配置，共4项，也需要修改：
* mapreduce.jobhistory.Webapp.address： 上一项已经说明
* mapreduce.jobhistory.intermediate-done-dir 查看默认配置  
  ![alt text](images/image-55.png)  
  配置中引用yarn.app.mapreduce.am.staging-dir，查看定义： 
  ![alt text](images/image-56.png)  
  定义到/tmp/hadoop-yarn/staging，有写权限问题，需要修改
* mapreduce.jobhistory.done-dir查看默认配置 ：  
  ![alt text](images/image-57.png)  
与上一项类似，都引用了yarn.app.mapreduce.am.staging-dir，所以这两项，都修改yarn.app.mapreduce.am.staging-dir的定义
* 以上都需要修改，同时还需要修改关联向
```xml
<property>
  <name>mapreduce.framework.name</name>
  <value>yarn</value>
  <description>The runtime framework for executing MapReduce jobs.
  Can be one of local, classic or yarn.
  </description>
</property>

<property>
  <name>mapreduce.jobhistory.address</name>
  <value>master:10020</value>
  <description>MapReduce JobHistory Server IPC host:port</description>
</property>

<property>
  <name>mapreduce.jobhistory.webapp.address</name>
  <value>master:19888</value>
  <description>MapReduce JobHistory Server Web UI host:port</description>
</property>

<property>
  <name>mapreduce.jobhistory.webapp.https.address</name>
  <value>master:19890</value>
  <description>
    The https address the MapReduce JobHistory Server WebApp is on.
  </description>
</property>
<property>
  <name>mapreduce.jobhistory.admin.address</name>
  <value>master:10033</value>
  <description>The address of the History server admin interface.</description>
</property>
<property>
  <name>yarn.app.mapreduce.am.staging-dir</name>
  <value>${hadoop.tmp.dir}/hadoop-yarn/staging</value>
  <description>The staging dir used while submitting jobs.
  </description>
</property>

```  
![alt text](images/image-58.png)  
### 2.8 workers
将datanode节点ip写入此文件，当用自动化脚本时，有时会读取此文件内容。例如：集群启动的自动化脚本，会读取此文件，从而启动datanode。
文件格式：一行一个。
注意：我们因为只有三个节点，所以为了验证概念，master先不写入workers，但是集群默认文件数据的副本数是3,因此需要三个datanode，在使用集群前，再将master写入workers文件，这样master既作namenode又作datanode.
## 3 编写分发脚本
* 每个节点都需要有软件：当前有两个：hadoop和java，软件目前在master上，需要从msater复制到其他节点；
* hadoop的配置需要在hadoop软件中的ect/hadoop目录下才有效，我们为了编辑方便，另外建立了目录，需要拷贝到所有节点
* 系统及配置：主要指.bashrc里增加的内容，如果所有的节点的操作系统完全相同（一般情况），可以拷贝，但当前操作系统不完全相同，只能采用内容拷贝方式
### 3.1 系统级配置
将master节点上.bashrc中添加的配置拷贝到另外两个节点中。
slave0  
![alt text](images/image-59.png)  
slave1  
![alt text](images/image-60.png)  
### 3.2 修正java软件错误
需要使用jdk，替换。
对于每个节点，需要修改
* .bashrc:JAVA_HOME
* hadoop-env.sh中的JAVA_HOME
当前软件和配置都没有分发。所以只修改master
添加hadoop软件的sbin目录到PATH，修改后 .bashrc添加的内容:
```sh
#my set
export JAVA_HOME=/home/bigdata/software/jdk1.8.0_351
export PATH=$JAVA_HOME/bin:$PATH
export HADOOP_HOME=/home/bigdata/software/hadoop-3.4.2
export PATH=$HADOOP_HOME/bin:$HADOOP_HOME/sbin:$PATH
```
master上测试：  
![alt text](images/image-61.png)  
### 3.3 分发软件
当前软件在master，需要传送到slave0和slave1,用scp命令
注意：hadoop要求所有节点hadoop相关软件要完全相同
用脚本分发，内容：
```sh
scp -r /home/bigdata/software slave0:/home/bigdata/
scp -r /home/bigdata/software slave1:/home/bigdata/
```  
![alt text](images/image-62.png)  
测试: 直接执行hadoop：
slave0:  
![alt text](images/image-63.png)  
slave1:  
![alt text](images/image-64.png)  
### 3.4 分发配置
当前配置文件在编辑目录，只有在hadoop软件的配置文件路径中才有效，所以需要拷贝到所有节点的配置路径，用scp：
```sh
scp /home/bigdata/hadoopConfig/config/* slave0:/home/bigdata/software/hadoop-3.4.2/etc/hadoop
scp /home/bigdata/hadoopConfig/config/* slave1:/home/bigdata/software/hadoop-3.4.2/etc/hadoop
scp /home/bigdata/hadoopConfig/config/* master:/home/bigdata/software/hadoop-3.4.2/etc/hadoop
```  
![alt text](images/image-65.png)  
### 3.5 namenode格式化
任何文件系统，在使用权都需要格式化。hadoop文件系统格式化，要在集群启动前执行，只能在namenode节点上，格式化ia会创建文件系统。集群启动后，namenode会将文件系统信息发送到其他节点。
如果启动过集群，再次进行格式化，会因为namdenode和datanode的文件系统信息不一致而进入安区模式，不允许数据进行操作，如果一定要再次进行格式化（小心小心），需要先关闭集群，然后删除所有节点上的数据文件，然后进行格式化。
namenode格式化命名：
```sh
hdfs namenode -format
```  
![alt text](images/image-66.png)  
![alt text](images/image-67.png)  
查看创建的文件系统路径：  
![alt text](images/image-68.png)  
slave0和slave1的数据文件,都没有：  
![alt text](images/image-69.png)  
![alt text](images/image-70.png)  
## 4 启动集群
### 4.1 启动hdfs：  
一般要求在namenode上执行：
```sh
start-dfs.sh
```  
![alt text](images/image-71.png)  
没有错误，一般认为已经启动成功了，用jps核实
* master:  
  ![alt text](images/image-72.png)  
* slave0:  
  ![alt text](images/image-73.png)  
* slave1:  
  ![alt text](images/image-74.png)  
### 4.2 启动yarn
一般要求在namenode上执行：
```sh
start-yarn.sh
```   
![alt text](images/image-75.png)  
用jps核实：
* master  
  ![alt text](images/image-76.png)
* slave0: 
  ![alt text](images/image-77.png)  
* slave1:  
  ![alt text](images/image-78.png)  
用web页面查看hdfs系统信息，ip:master:9870  
![alt text](images/image-79.png)  
## 5 hdfs常用命令
### 5.1 -put -copyFromLocal
从本地拷贝到hdfs：
用法:
```sh
hadoop fs -put 本地路径/本地文件（夹）名 hdfs路径（必须绝对路径）/本地文件（夹）名(如果与源同名，可以不写)
```  
![alt text](images/image-80.png)  
### 5.2 -ls
查看hdfs的内容。
```sh
hadoop fs -ls hdfs路径（必须写）
```  
![alt text](images/image-81.png)  
### 5.3 -get, -copyToLocal
从hdfs拷贝到本地：
用法:
```sh
hadoop fs -get hdfs路径（必须绝对路径）/本地文件（夹）名(如果与源同名，可以不写) 本地路径/本地文件（夹）名 
```  
![alt text](images/image-82.png)  
### 5.4 -mkdir
在hdfs上创建目录。
```sh
hadoop fs -mkdir hdfs路径（必须绝对路径）/文件（夹）名
```  
![alt text](images/image-83.png)  
### 5.5 -cat
显示hdfs上的文件内容。
```sh
hadoop fs -cat hdfs路径（必须绝对路径）/文件名
```  
![alt text](images/image-84.png)  
### 5.6 -touch
在hdfs上创建空文件
```sh
hadoop fs -touch hdfs路径（必须绝对路径）/文件名
```  
![alt text](images/image-85.png)  
### 5.7 -rm,-rmdir
都是删除，比较：
* -rm 可以删除文件，也可以删除文件夹，但需要参数[-r|-R]
* -rmdir只能删除空文件夹，这个命令设置的目的是数据安全  
![alt text](images/image-86.png)  
## 6 hdfs存储的基本原理
### 6.1 修改存储的副本数，改成1  
修改replication为1!  
![alt text](images/image-87.png)  
在hdfs-site.xml中添加：
```xml
<property>
  <name>dfs.replication</name>
  <value>1</value>
</property>
```  
![alt text](images/image-88.png)  
分发配置  
![alt text](images/image-89.png)  
### 6.2 存储原理
#### 6.2.1 存储位置  
1) namenode
   名字节点，保存目录结构，所以目录和文件名都存储在这里。
2) datanode
   只存储文件内容。
   例子1：建立空文件 ，datanode上没有存储内容  
   ![alt text](images/image-90.png)  
   ![alt text](images/image-91.png)  
   例子2： 在上面空文件中添加内容  
   ![alt text](images/image-92.png)
   查看存储位置： 
   ![alt text](images/image-93.png)
   文件存储在slave1  
   在namenode上对应存储： 
   ![alt text](images/image-94.png)  
#### 6.2.2 namenode存储信息查看  
![alt text](images/image-95.png)
#### 6.2.3 datanode存储信息查看  
![alt text](images/image-96.png)  
#### 6.2.4 文件分块存储  
上传一个大于1个block size的文件：
当前block size 128MB：  
![alt text](images/image-97.png)  
传一个大于128MB的文件：  
![alt text](images/image-98.png)  
![alt text](images/image-99.png)  
![alt text](images/image-100.png)  
2个块的详细信息：  
![alt text](images/image-101.png)  
![alt text](images/image-102.png)
证明这两个块是我们上传的文件：方法是将这两个块拼接起来，看属性，因为是压缩文件，如果解压正常，说明文件没有被修改。  
找block0:  
![alt text](images/image-103.png)  
找block1:  
![alt text](images/image-104.png)  
合并文件：
通过上2步操作，已经将2部分拷贝到了slave0的家目录下：  
![alt text](images/image-105.png)  
合并bing查看：  
![alt text](images/image-106.png)  
对比原始文件属性：  
![alt text](images/image-107.png)
两者是完全相同的
解压缩合并的文件：  
![alt text](images/image-108.png)  
![alt text](images/image-109.png)  
解压过程没有错误  
## 7 使用远程hdfs
条件：  
* 必须使用与远程集群相同的用户名
* 本机必须有版本类似软件
* hadoop配置基本类似  
### 7.1 使用方法  
1）在命令中写入完整的远程集群的url
  例如：
  ```sh
  hadoop fs -mkdir hdfs://172.21.2.5:9000/230110900228
  ```
2）修改域名hosts文件的namenode到远程的namenode的ip
  将命令与本地集群相同，例如：
  ```sh
  hadoop fs -mkdir /230110900228
  ```
### 7.2 运行mapreduce例子
   目的是测试hadoop的计算资源是否可以正常使用
   注意：
   hadoop在进行集群计算时，不可以访问本地文件，所以文件都要放到hdfs上
   首先检查hdfs是否有问题,将local模式下的例子放到集群上运行： 
   ![alt text](images/image-110.png)  
   例子一共有四步：
   (1)一个保存运行数据的目录
   ```sh
   hadoop fs -mkdir /runExample
   ```   
   ![alt text](images/image-111.png)  
   (2)创建一个保存输入文件的目录
  ```sh
  hadoop fs -mkdir /runExample/input 
  ```  
  ![alt text](images/image-112.png)  
  (3) 拷贝hadoop配置文件路径下的所.xml到input
  ```sh
  hadoop fs -put /home/bigdata/software/hadoop-3.4.2/etc/hadoop/*.xml /runExample/input 
  ```
  或者：
  ```sh
  hadoop fs -put ${HADOOP_HOME}/etc/hadoop/*.xml/runExample/input 
  ```  
  ![alt text](images/image-113.png)  
  (4)运行程序：
  命令：
  ```sh
  hadoop jar ${HADOOP_HOME}/share/hadoop/mapreduce/hadoop-mapreduce-examples-3.4.2.jar grep /runExample/input /runExample/output 'dfs[a-z.]+'
  ```  
  ![alt text](images/image-114.png)  
  程序运行出错，错误原因及改正方法：  
  ![alt text](images/image-115.png)  
  ```xml
<property>
  <name>HADOOP_HOME</name>
  <value>/home/bigdata/software/hadoop-3.4.2</value>
</property>
  <property>
  <name>yarn.app.mapreduce.am.env</name>
  <value>HADOOP_MAPRED_HOME=${HADOOP_HOME}</value>
</property>
<property>
  <name>mapreduce.map.env</name>
  <value>HADOOP_MAPRED_HOME=${HADOOP_HOME}</value>
</property>
<property>
  <name>mapreduce.reduce.env</name>
  <value>HADOOP_MAPRED_HOME=${HADOOP_HOME}</value>
</property>
  ```  
  ![alt text](images/image-116.png)  
  分发配置文件，重新执行程序  
  ![alt text](images/image-117.png)  
  ![alt text](images/image-118.png)  
  (5) 查看运行结果
  ```sh
  hadoop fs -cat /runExample/output/*
  ```  
  ![alt text](images/image-119.png)  
### 7.3 hadoop集群常态化参数调整
需要调整的是replication,调整到3,但是当前datanode只有两个，需要将master添加到datanode，添加办法：在workers文件中添加master，然后关闭集群，再启动集群，运行mapreduce例子进行测试  
![alt text](images/image-120.png)  
## 8 scala入门
### 8.1 scale 语言语言环境建立
#### 8.1.1 scale语言包  
下载，解压缩  
![alt text](images/image-121.png)  
配置环境，需要配置的内容：
* SCALA_HOME
* 配置scale下的bin到PATH
编辑.bashrc，添加如下内容:
```sh
export SCALA_HOME=/home/bigdata/software/scala-2.12.15
export PATH=${SCALA_HOME}/bin:$PATH
```  
![alt text](images/image-122.png)  
测试:  
![alt text](images/image-123.png)  
#### 8.1.2 用spark的编成环境  
下载，解压缩：
```sh
tar -zxvf spark-3.5.6-bin-hadoop3.tgz
```  
![alt text](images/image-124.png)  
配置环境，需要配置的内容：
* SPARK_HOME
* 配置scale下的bin到PATH,sbin可以不用配置到PATH（我们不使用spark集群）
编辑.bashrc，添加如下内容:
```sh
export SPARK_HOME=/home/bigdata/software/spark-3.5.6
export PATH=${SPARK_HOME}/bin:$PATH
```  
![alt text](images/image-125.png)  
![alt text](images/image-126.png)  
### 8.2 scale 变量声明
#### 8.2.1 scale的变量生命格式
scale的变量声明格式：
```java
val | var 变量名：数据类型=初始值
```
其中：
* val 或者 var 必须要写，val类似其他语言的常量，var类似其他语言的变量
* 数据类型可以不写，系统会根据初始值自动判断，但是一般是:String,Int,Double,不是所有类型都可以判断，数据类型可以用显式类型数据（数据后加表示类型的字母），这样就不用写数据类型了
* 初始值：必须写。
#### 8.2.2 基本数据类型  
![alt text](images/image-127.png)  
### 8.3 scale的运算符
#### 8.3.1 算术运算符
与其他语言类似
#### 8.3.2 关系运算符
与其他语言类似
#### 8.3.3 逻辑操作符
与其他语言类似
#### 8.3.4 位操作符
与其他语言类似
#### 8.3.5 赋值运算符
与其他语言类似
### 8.4 语句块的（返回）值
#### 8.4.1 什么是语句块
从逻辑上或形式上（{}）构成一个独立的命名空间，这个就是语句块。
#### 8.4.2 语句块的（返回）值
语句块中最后一个执行语句的值就是本语句块返回的值  
![alt text](images/image-128.png)  
#### 8.5 if
val b=if(a<10) 10 else 100
if(a<10>) b=10;else b=100;
if 语句的scala形式写法:
```java
object Main {
  def main(args: Array[String]): Unit = {
    val input1=80
    val result=if (input1<60) "不及格"
    else if(input1<85) "中等"
    else "优秀"
    println(result)
  }
}
```
最后result为中等，可以作为赋值语句的右值,if语句可以作为for循环的控制
![alt text](images/image-129.png)  
if 与其他语言类似，但是可以用语句块的值来编程，如：  
![alt text](images/image-130.png)  
### 8.6 使用scala语言集成开发环境
使用idea，下载，解压缩，配置bin路径到环境变量PATH，编辑.bashrc,添加如下内容：
```sh
export PATH=/home/bigdata/software/idea-IC/bin:$PATH
```
使用命令：
```sh
idea
```
打开idea集成开发环境，选择接受协议： 
![alt text](images/image-131.png)   
新建project 
![alt text](images/image-132.png)  
界面左侧没有scala语言选项，需要添加插件：  
![alt text](images/image-133.png)  
![alt text](images/image-134.png)  
![alt text](images/image-135.png)  
检验：
![alt text](images/image-136.png)  
### 8.7 for
for 与其他语言的差距大，语法形似:
* 基本语法：
for（变量<-集合）{
    循环体
} 
![alt text](images/image-137.png)
 * 帶守護的for:
在scala的循環語句中，沒有break和continue,用守衛實現，守衛是在for的括弧中用if，条件为真，参与循环
for（变量<-集合 if 語句）{
    循环体
}
![alt text](images/image-138.png)  
* 嵌套for
 for（变量<-集合(外层) ；变量<-集合(内层)）{
    循环体
}  
![alt text](images/image-139.png)  
* 嵌套for带守卫
 for（变量<-集合(外层) if(语句)；变量<-集合(内层) if(语句)）{
    循环体
}  
![alt text](images/image-140.png)  
 for（变量<-集合(外层)；变量<-集合(内层) if(语句)）{
    循环体
}  
![alt text](images/image-141.png)  
### 8.8 while,do-while
跟其他语言类似
### 8.9 引用数据类型
* scala全部用（）
* 需要用字母区别数据类型：数组Array,映射（其他语言的字典）Map，元组不用，列表list，集合set
### 8.10 元素访问方式
（1） Array：与其他语言相同，用索引访问元素，从0开始  
![alt text](images/image-142.png)
Array可以保存不同的数据类型，但是不同的数据类型会出现索引访问问题
（2）Map：数据写的方式与其他语言相差大，但是访问形式相同，都是用建取值
![alt text](images/image-143.png)  
 (3)Tuple:使用序号访问元素，从1开始，而且写法与其他语言不同  
 ![alt text](images/image-144.png)  
### 8.11 函数
#### 8.11.1 函数
定义语法：
  1) 具名函数定义
```java
def 函数名（形参表）：返回值类型={
  函数体
}
```
行参表语法：行参名1：数据类型,行参名2：数据类型,...;
返回值：可以不写，系统会按照函数体自动判断，注意：是否与程序员的目标一致
与其他语言一样:
* 形参也可以是默认参数，放到最后面；
* 实际参数默认是按照位置进行使用的，但也可以不按照位置顺序进行使用，这时候要用形参名  
  ![alt text](images/image-145.png)  
2) 匿名函数定义
```java
  (形参表)：返回值类型=>{
      函数体
}
```  
匿名函数如何调用：
* 作为函数的实际参数，换位置进行调用
* 使用函数字面量的概念，将匿名函数扶植給一个变量，用此变量进行调用  
#### 8.11.2 高阶函数
参数或返回值是函数的函数。
#### 8.11.3 函数的参数是函数
定义语法：
  1) 具名函数定义
```java
def 函数名（形参表）：返回值类型={
  函数体
}
```
形参表中包括作为参数的函数，作为参数的函数语法：
```java
函数形参名：函数类型
```
函数类型写法：
```java
(只有形参数据类型的形参表)=>返回值类型
```
例子1：具名函数作为参数： 
![alt text](images/image-146.png)  
例子2：匿名函数作为参数： 
![alt text](images/image-147.png)  
匿名函数作为参数时，可不写形参的数据类型，在定义的时候已经写过：  
![alt text](images/image-148.png)  
2) 匿名函数作为参数占为符"_"的使用
    目的：简化匿名参数的写法。
    什么时候可以使用占为符：
    * 形参在函数体中只出现一次
    * 形参在函数体只出现的顺序与形参表顺序一致
  使用占为符时，匿名函数不写参数表，只写函数体：例如：
  加法函数：
  ```java
  (a:Int,b:Int)=>{a+b}
  ```
  简化为
  ```java
  _+_
  ```  
![alt text](images/image-149.png)  
#### 8.11.4 函数的返回值是函数
语法：
```java
def 函数名（形参表）：返回值类型={
  函数体
}
```
返回值类型是函数类型，函数类型写法
函数类型写法：
```java
(只有形参数据类型的形参表)=>返回值类型
```
例子1：基本写法  
![alt text](images/image-150.png)  
例子2：匿名函数（标准写法）/作为返回函数  
![alt text](images/image-151.png)  
例子3：占为符写法  
![alt text](images/image-152.png)  
## 9 Spark 编程
### 9.1 基本概念
1) RDD:
RDD是Spark的基本数据结构，可以实现并行计算，方式主要在分区
2）粗粒度和细粒度
* 粗粒度：计算只关注到的分区，分区内不关注。spark程序用yarn集群计算，只能粗粒度
* 细粒度：分区内也进行编成处理，需要spark集群
3）宽依赖和窄依赖
*  窄依赖：本计算只依赖本区上次的计算结果
*  宽依赖：本计算依赖多个区上次的计算结果，多个区之间有数据流动（shuffle），大部分情况需要通过网络，网路带宽对数据计算有很大的影响，尽量减少宽依赖计算
4) DAG(有向无环图)
   RDD的计算流程是DAG，从生成RDD到输出，是有向的，中间没闭环。
   DAG通过sparkUI查看，DAG是spark编成的最重要的优化依据。
5）RDD计算操作分为两种：转换，行动
* RDD的绝大部分操作都是转换，转换计算后的结果一定是RDD，所以可以用链式写法，转化操作全部是惰性，只有遇到行动操作才能进行计算，之前只进行语法检查和操作过程记录
* 行动操作的结果一般不是RDD，所以一般是最后的计算
### 9.2 生成RDD  
#### 9.2.1 通过文件生成RDD
1） 集成开发环境
（1）spark开发环境的建立
需要先在项目中添加spark的库，然后建立spark context,建立一个idea的项目
![alt text](images/image-153.png)  
菜单->File->Project Structure:
![alt text](images/image-154.png)  
点击中间栏+，选java：  
![alt text](images/image-155.png)  
找到spark软件包下的jars目录，添加目录下所有文件：  
![alt text](images/image-156.png)  
等待加载完,没问题，建盘输入自动添加import
```java
import org.apache.spark.{SparkConf, SparkContext}
object Main {
  def main(args: Array[String]): Unit = {
    val conf=new SparkConf().setAppName("testSpark").setMaster("local[*]")
    val sc=new SparkContext(conf)
    println(s"hello")

  }
}


```  
(2) 编写生成
2）spark-shell  
![alt text](images/image-157.png)  
#### 9.2.2 程序中的数据创建RDD
```java
val a1=Array(1,2,3,4,5)
val rdd1=sc.parallelize(a1)
```
### 9.3 转换操作
所有的转换操作的返回值都是RDD
#### 9.3.1 filter(func)
窄依赖
功能：作为参赛的func的返回值要求是布尔型。将收入数据的每一个元素作为func的实参，如果func的返回值是真，然后组成一个新的RDD返回.
例子：
```java
import org.apache.spark.{SparkConf, SparkContext}
object Main {
  def main(args: Array[String]): Unit = {
    val conf=new SparkConf().setAppName("testSpark").setMaster("local[*]")
    val sc=new SparkContext(conf)
    val rdd1=sc.textFile("/home/bigdata/IdeaProjects/testSpark/input/")
    val rdd2=rdd1.filter(x=>x.length>3)
    rdd2.foreach(println)
    Thread.sleep(1000*60*5)
    sc.stop()
  }
}
```  
![alt text](images/image-158.png)  
DAG:  
![alt text](images/image-159.png)  
例子2:  
![alt text](images/image-160.png)  
DAG:  
![alt text](images/image-161.png)  
#### 9.3.2 map(func)  
窄依赖 
功能：将输入RDD中每一个元素经过fnac处理后生成一个新的RDD。
例子1：加法  
![alt text](images/image-162.png)  
DAG：  
![alt text](images/image-163.png)  
例子2：数据变形：将每个元素变形为（元素，abc）形式
```java
import org.apache.spark.{SparkConf, SparkContext}
object Main {
  def main(args: Array[String]): Unit = {
    val conf=new SparkConf().setAppName("testSpark").setMaster("local[*]")
    val sc=new SparkContext(conf)
    val rdd1=sc.textFile("/home/bigdata/IdeaProjects/testSpark/input/")
    // val a1=Array(1,2,3,4,5)
    // val rdd1=sc.parallelize(a1)
    val rdd2=rdd1.map(x=>(x,"abc"))
    rdd2.foreach(println)
    Thread.sleep(1000*60*5)
    sc.stop()
  }
}
```  
![alt text](images/image-164.png)  
例子3：数据重组：Array(Array("a",1,2),Array("b",3,4),Array("c",5,6)) 每个元素的最后一个和第一个组成新的数据（2,“a”）
```java
import org.apache.spark.{SparkConf, SparkContext}
object Main {
  def main(args: Array[String]): Unit = {
    val conf=new SparkConf().setAppName("testSpark").setMaster("local[*]")
    val sc=new SparkContext(conf)
    //val rdd1=sc.textFile("/home/bigdata/IdeaProjects/testSpark/input/")
     val a1=Array(Array("a",1,2),Array("b",3,4),Array("c",5,6))
    val rdd1=sc.parallelize(a1)
    val rdd2=rdd1.map(x=>(x(2),x(0)))
    rdd2.foreach(println)
    Thread.sleep(1000*60*5)
    sc.stop()
  }
}  
```  
![alt text](images/image-165.png)  
DAG:  
![alt text](images/image-166.png)  
#### 9.3.3 flatMap(func)
窄依赖
功能：与map类似，将RDD中的每一个元素送到func进行处理，在组成新的RDD时，忽略元素之间的分隔（多维变一维）
例子：英文分词：  
![alt text](images/image-167.png)  
```java
import org.apache.spark.{SparkConf, SparkContext}
object Main {
  def main(args: Array[String]): Unit = {
    val conf=new SparkConf().setAppName("testSpark").setMaster("local[*]")
    val sc=new SparkContext(conf)
    val rdd1=sc.textFile("/home/bigdata/IdeaProjects/testSpark/input/")
      .flatMap(x=>x.split(" "))
      .saveAsTextFile("/home/bigdata/IdeaProjects/testSpark/output/")

     //val a1=Array(Array("a",1,2),Array("b",3,4),Array("c",5,6))
    //val rdd1=sc.parallelize(a1)
    //val rdd2=rdd1.map(x=>(x(2),x(0)))
    //rdd2.foreach(println)
    Thread.sleep(1000*60*5)
    sc.stop()
  }
}
```  
![alt text](images/image-168.png)  
![alt text](images/image-169.png)  
#### 9.3.4 reduceBykey(func)
宽依赖
功能：输入数据要求是元组，元组内必须且只能两个元素，前一个是k，后一个是v，从而认为（K，V）是一个键值对，将相同的k数据通过function进行聚合，然后组成新的RDD，func只是针对V的操作
例子：wordcount：统计单词的次数
计算过程：
将文件生成RDD->数据过滤filter -> 分词 -》组合数据，将每个单词组成（单词，1）形式->聚合(reduceBykey)将相同的单词加1->持久化结果
```java
import org.apache.spark.{SparkConf, SparkContext}
object Main {
  def main(args: Array[String]): Unit = {
    val conf=new SparkConf().setAppName("testSpark").setMaster("local[*]")
    val sc=new SparkContext(conf)
    val rdd1=sc.textFile("/home/bigdata/IdeaProjects/testSpark/input/")
      .flatMap(x=>x.split(" "))
      .map(x=>(x,1))
      .reduceByKey(_+_)
      .saveAsTextFile("/home/bigdata/IdeaProjects/testSpark/output3/")

     //val a1=Array(Array("a",1,2),Array("b",3,4),Array("c",5,6))
    //val rdd1=sc.parallelize(a1)
    //val rdd2=rdd1.map(x=>(x(2),x(0)))
    //rdd2.foreach(println)
    Thread.sleep(1000*60*5)
    sc.stop()
  }
}
```
RDD:  
![alt text](images/image-170.png)  
![alt text](images/image-171.png)  
### 9.4 行动操作
1) count():返回数据集中的元素个数
2) collect():以数组形式返回i数据集中的元素
3) foreach(func):将RDD中的每个元素放到func中执行
4) saveAsTextFile(path):将RDD数据保存到path路径下，文件数量与分区数量有关：一般情况下，每个分区数据保存为一个文件，另一个文件是空的，但是用文件名表示状态
### 9.5 SparkUI中的相关概念
1）Job
一般情况下，action数量对应job的数量。
2）stage
宽依赖操作将DAG分为不同的stage，在同一个stage中，分区不发生改变（或者说，同一个stage中的计算都是窄依赖计算）
3）task
一个stage中一个分区的计算是一个task。
### 9.6 spark计算中的分区
核心问题，为了保证效率，必须确保分区数据平衡
分区的建立：
* 生成RDD时：所有生成RDD的计算都有一个参数，指定最小分区数，但是实际分区数是由系统决定。
* 所有的宽依赖计算，都有一个参数指定实际的分区数
* 单独的调整分区算法repartition：使用目的是为了平衡分区数据，必须考虑有shuffle，资源消耗非常大
### 9.7 分区数据平衡
以wordcount程序为例
1）建立RDD时的分区平衡问题  
原始数据：
![alt text](images/image-172.png)
分区数据：  
![alt text](images/image-173.png)  
当前RDD分区数据及其不平衡，有两个分区没有数据，考虑到当前原始数据少，增加数据后查看。
原始数据:  
![alt text](images/image-174.png)  
分区数据：  
![alt text](images/image-175.png)  
rdd依然不平衡
2）不平衡的数据如何平衡
在生成不平衡的RDD分区数据后，直接用repartition是没有效果的，因为原始数据中，不同元素的长度差距非常大。
程序：
```java
import org.apache.spark.{SparkConf, SparkContext}
object Main {
  def main(args: Array[String]): Unit = {
    val conf=new SparkConf().setAppName("testSpark").setMaster("local[*]")
    val sc=new SparkContext(conf)
    sc.textFile("/home/bigdata/IdeaProjects/testSpark/input/",3)
      .flatMap(x=>x.split(" "))
      .repartition(4)
//      .map(x=>(x,1))
//      .reduceByKey(_+_,1)
      .saveAsTextFile("/home/bigdata/IdeaProjects/testSpark/output11/")
    //rdd1.foreach(println)
     //val a1=Array(Array("a",1,2),Array("b",3,4),Array("c",5,6))
    //val rdd1=sc.parallelize(a1)
    Thread.sleep(1000*60*5)
    sc.stop()
  }
}

```
查看数据：  
![alt text](images/image-176.png)  
数据已经平衡
带有数据平衡的wordcount程序：
```java
import org.apache.spark.{SparkConf, SparkContext}
object Main {
  def main(args: Array[String]): Unit = {
    val conf=new SparkConf().setAppName("testSpark").setMaster("local[*]")
    val sc=new SparkContext(conf)
    sc.textFile("/home/bigdata/IdeaProjects/testSpark/input/",3)
      .flatMap(x=>x.split(" "))
      .repartition(4)
      .map(x=>(x,1))
      .reduceByKey(_+_,1)
      .saveAsTextFile("/home/bigdata/IdeaProjects/testSpark/output13/")
    //rdd1.foreach(println)
     //val a1=Array(Array("a",1,2),Array("b",3,4),Array("c",5,6))
    //val rdd1=sc.parallelize(a1)
    Thread.sleep(1000*60*5)
    sc.stop()
  }
}
```
DAG:  
![alt text](images/image-177.png)  
## 10 电影评分实例
### 10.1 数据集
数据文件有3个:
* ratings.dat:
  格式：UserID：：MoiveID::Rating::Timestamp
  rating时5星评分：1～5
* users.dat:
  格式:UserID：：Gender::Age::Occupation::Zip-code
* movies.dat:
  格式：MovieID::Title::Genres
### 10.2 查找评分前10的电影名
分析：
* 评分前10的依据：平均分比较合理
* 需要两个数据文件：ratings.dat,movies.dat
* ratings.dat需要：MovieID::Rating
* movies.dat需要：MovieID::Title
* 平均分的计算：总分/评分次数，只需要ratings.dat的数据
* 按平均分排序
* 聚合，添加电影名
### 10.3 计算过程
#### 10.3.1 构建开发环境  
![alt text](images/image-178.png)  
![alt text](images/image-179.png)  
![alt text](images/image-180.png)  
![alt text](images/image-181.png)  
#### 10.3.2 生成需要的RDD
生成过程：读取文件生成初始RDD->分割->提取需要的数据
c数据后：用什么数据类型进行保存
```java
 val ratingsRdd=sc.textFile("/home/bigdata/ml-1m/ratings.dat")
      .map(_.split("::"))
      .map(x=>(x(0),x(1)))
    val moviesRdd=sc.textFile("/home/bigdata/ml-1m/movies.dat")
      .map(_.split("::"))
      .map(x=>(x(0),x(1)))
  
```  
![alt text](images/image-182.png)  
#### 10.3.3 计算ratings的总分
使用reduceBykey
```java
val sumRatings=ratingsRdd.reduceByKey(_+_)
```  
#### 10.3.4 计算评分次数
```java
val countRatings=ratingsRdd.map(x=>(x._1,1.toDouble)).reduceByKey(_+_)
```  
#### 10.3.5 计算平均分
对于同一个moiveTD，计算：总分/平均分，先要对数据进行聚合,join
```java
 val avgRatings= sumRatings.join(countRatings).map(x=>(x._1,x._2._1/x._2._2))
      .foreach(println(_))
```  
![alt text](images/image-183.png)  
#### 10.3.6 排序
1）sortBykey
```java
 val avgRatings= sumRatings.join(countRatings).map(x=>(x._1,x._2._1/x._2._2))
       .map(x=>(x._2,x._1))
       .sortByKey(ascending = false)
       .map(x=>(x._2,x._1))
       .take(10)
      .foreach(println(_))
```  
![alt text](images/image-184.png)  
排名前十的电影平均分都是5.0,数据是不正常的，不能截取数据，一般大数据环境的计算都是最后才截取的
2）sortBy
```java
val avgRatings= sumRatings.join(countRatings).map(x=>(x._1,x._2._1/x._2._2))
       .sortBy(x=>x._2,ascending = false)
//       .map(x=>(x._2,x._1))
//       .sortByKey(ascending = false)
//       .map(x=>(x._2,x._1))
       .take(10)
      .foreach(println(_))
```  
![alt text](images/image-185.png)  
#### 10.3.7 加入电影名
```java
val avgRatings= sumRatings.join(countRatings).map(x=>(x._1,x._2._1/x._2._2))
       .sortBy(x=>x._2,ascending = false)
       .join(moviesRdd)
       .map(x=>(x._1,x._2._2,x._2._1))
       .take(10)
      .foreach(println(_))
```  
![alt text](images/image-186.png)  
```java
val avgRatings= sumRatings.join(countRatings).map(x=>(x._1,x._2._1/x._2._2))
//       .sortBy(x=>x._2,ascending = false)
       .join(moviesRdd)
       .map(x=>(x._1,x._2._2,x._2._1))
       .sortBy(x=>x._3,ascending = false)
//       .map(x=>(x._2,x._1))
//       .sortByKey(ascending = false)
//       .map(x=>(x._2,x._1))
       .take(10)
      .foreach(println(_))
```  
![alt text](images/image-187.png)  
![alt text](images/image-188.png)  
#### 10.3.8 程序优化
##### 10.3.8.1 写成链式写法
```java
import org.apache.spark.{SparkConf, SparkContext}
object movieRatings10 {
  def main(args: Array[String]): Unit = {
    val conf=new SparkConf().setAppName("movieRatings10").setMaster("local[*]")
    val sc=new SparkContext(conf)
    val ratingsRdd=sc.textFile("/home/bigdata/ml-1m/ratings.dat")
      .map(_.split("::"))
      .map(x=>(x(1),x(2).toDouble))
    val moviesRdd=sc.textFile("/home/bigdata/ml-1m/movies.dat")
      .map(_.split("::"))
      .map(x=>(x(0),x(1)))
    val countRatings=ratingsRdd.map(x=>(x._1,1.toDouble)).reduceByKey(_+_)
    ratingsRdd
      .reduceByKey(_+_)
      .join(countRatings)
      .map(x=>(x._1,x._2._1/x._2._2))
      .join(moviesRdd)
      .map(x=>(x._1,x._2._2,x._2._1))
      .sortBy(x=>x._3, ascending = false)
      .take(10).foreach(println(_))
    Thread.sleep(1000*60*2)
    sc.stop()
  }
```
DAG：  
![alt text](images/image-189.png)  
分析：
* 输入数据文件有2个，现在图上有三个输入，应该改成2个
* 如果输入数据后只有两个链，那么图上如下内容应该减去：
  ![alt text](images/image-190.png)  
  ![alt text](images/image-191.png)  
##### 10.3.8.2 优化计算链  
```java
import org.apache.spark.{SparkConf, SparkContext}
object movieRatings10 {
  def main(args: Array[String]): Unit = {
    val conf=new SparkConf().setAppName("movieRatings10").setMaster("local[*]")
    val sc=new SparkContext(conf)
    val moviesRdd=sc.textFile("/home/bigdata/ml-1m/movies.dat")
      .map(_.split("::"))
      .map(x=>(x(0),x(1)))
    //val countRatings=ratingsRdd.map(x=>(x._1,1.toDouble)).reduceByKey(_+_)
    sc.textFile("/home/bigdata/ml-1m/ratings.dat")
      .map(_.split("::"))
      .map(x=>(x(1),(x(2).toDouble,1.toDouble)))
      .reduceByKey((x,y)=>(x._1+y._1,x._2+y._2))
      .map(x=>(x._1,x._2._1/x._2._2))
      .join(moviesRdd)
      .map(x=>(x._1,x._2._2,x._2._1))
      .sortBy(x=>x._3, ascending = false)
      .take(10).foreach(println(_))
    Thread.sleep(1000*60*2)
    sc.stop()
  }

}
```  
![alt text](images/image-192.png)  
![alt text](images/image-193.png)  
##### 10.3.8.3 计算结果优化
当前计算结果全部都是平均分5.0,就说所有观众都是给5星，违反常识，一般出现以下的情况：
* 观影人数非常少
* 数据出错
  先通过评分次数查看，将评分次数带入到结果中
```java
import org.apache.spark.{SparkConf, SparkContext}
object movieRatings10 {
  def main(args: Array[String]): Unit = {
    val conf=new SparkConf().setAppName("movieRatings10").setMaster("local[*]")
    val sc=new SparkContext(conf)
    val moviesRdd=sc.textFile("/home/bigdata/ml-1m/movies.dat")
      .map(_.split("::"))
      .map(x=>(x(0),x(1)))
    //val countRatings=ratingsRdd.map(x=>(x._1,1.toDouble)).reduceByKey(_+_)
    sc.textFile("/home/bigdata/ml-1m/ratings.dat")
      .map(_.split("::"))
      .map(x=>(x(1),(x(2).toDouble,1.toDouble)))
      .reduceByKey((x,y)=>(x._1+y._1,x._2+y._2))
      .map(x=>(x._1,(x._2._1/x._2._2,x._2._2)))
      .join(moviesRdd)
      .map(x=>(x._1,x._2._2,x._2._1._1,x._2._1._2))
      .sortBy(x=>x._3, ascending = false)
      .take(10).foreach(println(_))
    Thread.sleep(1000*60*2)
    sc.stop()
  }

}
```
DAG:  
![alt text](images/image-194.png)  
并未发生明显变化
计算结果：  
![alt text](images/image-195.png)  
结论：因为评分次数非常少，造成平均分是5.0
2）处理
评分次数多少作为依据？
* 票房收入率：数据没有
* 观影人数：数据每有
* 只能使用评分次数:按照评分次数较大的位置进行分段
修改程序，目地是找到一个合理的评分次数，修改内容：
* 结果进行存储
* 按照评分次数进行排序
  修改程序：
```java
import org.apache.spark.{SparkConf, SparkContext}
object movieRatings10 {
  def main(args: Array[String]): Unit = {
    val conf=new SparkConf().setAppName("movieRatings10").setMaster("local[*]")
    val sc=new SparkContext(conf)
    val moviesRdd=sc.textFile("/home/bigdata/ml-1m/movies.dat")
      .map(_.split("::"))
      .map(x=>(x(0),x(1)))
    //val countRatings=ratingsRdd.map(x=>(x._1,1.toDouble)).reduceByKey(_+_)
    sc.textFile("/home/bigdata/ml-1m/ratings.dat")
      .map(_.split("::"))
      .map(x=>(x(1),(x(2).toDouble,1.toDouble)))
      .reduceByKey((x,y)=>(x._1+y._1,x._2+y._2))
      .map(x=>(x._2._2,1))
      .reduceByKey(_+_,1)
      .sortByKey()
      .saveAsTextFile("/home/bigdata/countOut/out2")
//      .map(x=>(x._1,(x._2._1/x._2._2,x._2._2)))
//      .join(moviesRdd)
//      .map(x=>(x._1,x._2._2,x._2._1._1,x._2._1._2))
//      .sortBy(x=>x._4)
//      .saveAsTextFile("/home/bigdata/IdeaProjects/movieCountOut/out1")
      //.take(10).foreach(println(_))
    Thread.sleep(1000*60*2)
    sc.stop()
  }

}
```
运行结果：
![alt text](images/image-196.png)  
![alt text](images/image-197.png)  
结论：根据图形分析，认为评分次数在150以上，可以作为评分次数的参考标准
3）过滤数据
修改程序：
```java
import org.apache.spark.{SparkConf, SparkContext}
object movieRatings10 {
  def main(args: Array[String]): Unit = {
    val conf=new SparkConf().setAppName("movieRatings10").setMaster("local[*]")
    val sc=new SparkContext(conf)
    val moviesRdd=sc.textFile("/home/bigdata/ml-1m/movies.dat")
      .map(_.split("::"))
      .map(x=>(x(0),x(1)))
    //val countRatings=ratingsRdd.map(x=>(x._1,1.toDouble)).reduceByKey(_+_)
    sc.textFile("/home/bigdata/ml-1m/ratings.dat")
      .map(_.split("::"))
      .map(x=>(x(1),(x(2).toDouble,1.toDouble)))
      .reduceByKey((x,y)=>(x._1+y._1,x._2+y._2))
//      .map(x=>(x._2._2,1))
//      .reduceByKey(_+_,1)
//      .sortByKey()
//      .saveAsTextFile("/home/bigdata/countOut/out2")
      .filter(x=>x._2._2>150)
      .map(x=>(x._1,(x._2._1/x._2._2,x._2._2)))
      .join(moviesRdd)
      .map(x=>(x._1,x._2._2,x._2._1._1,x._2._1._2))
      .sortBy(x=>x._3,ascending = false,numPartitions = 1)
      //.saveAsTex
  }

}
```
运行结果：  
![alt text](images/image-198.png)  
![alt text](images/image-199.png)  
### 10.4 生成jar包
#### 10.4.1 整理程序，以文件形式保存输出
```java
import org.apache.spark.{SparkConf, SparkContext}
object movieRatings10 {
  def main(args: Array[String]): Unit = {
    val conf=new SparkConf().setAppName("movieRatings10").setMaster("local[*]")
    val sc=new SparkContext(conf)
    val moviesRdd=sc.textFile("/home/bigdata/ml-1m/movies.dat")
      .map(_.split("::"))
      .map(x=>(x(0),x(1)))
    //val countRatings=ratingsRdd.map(x=>(x._1,1.toDouble)).reduceByKey(_+_)
    sc.textFile("/home/bigdata/ml-1m/ratings.dat")
      .map(_.split("::"))
      .map(x=>(x(1),(x(2).toDouble,1.toDouble)))
      .reduceByKey((x,y)=>(x._1+y._1,x._2+y._2))
      .filter(x=>x._2._2>150)
      .map(x=>(x._1,(x._2._1/x._2._2,x._2._2)))
      .join(moviesRdd)
      .map(x=>(x._1,x._2._2,x._2._1._1,x._2._1._2))
      .sortBy(_._3,ascending = false,numPartitions = 1)
      .saveAsTextFile("/home/bigdata/countOut/out4")
      //.take(10).foreach(println(_))
    Thread.sleep(1000*60*2)
    sc.stop()
  }

}
```  
#### 10.4.2 生成jar包前需要对程序进行修改，以适应hadooop集群的运行，包括：
1）修改程序，输入，输出路径改成运行时参数，即main函数的参数，修改后需要测试
2）输入，输出路经的测试还需要hdfs文件进行测试
3）根据hadoop集群的资源，确定分区数，并修改代码，将numPartitions参数设置为合理的值
4）删除运行环境设置：setMaster("local[*]")，在submit时在指定
#### 10.4.3 输入，输出路径改称运行参数
```java
import org.apache.spark.{SparkConf, SparkContext}
object movieRatings10 {
  def main(args: Array[String]): Unit = {
    val conf=new SparkConf().setAppName("movieRatings10").setMaster("local[*]")
    val sc=new SparkContext(conf)
    val moviesRdd=sc.textFile(args(0))//("/home/bigdata/ml-1m/movies.dat")
      .map(_.split("::"))
      .map(x=>(x(0),x(1)))
    //val countRatings=ratingsRdd.map(x=>(x._1,1.toDouble)).reduceByKey(_+_)
    sc.textFile("/home/bigdata/ml-1m/ratings.dat")
      .map(_.split("::"))
      .map(x=>(x(1),(x(2).toDouble,1.toDouble)))
      .reduceByKey((x,y)=>(x._1+y._1,x._2+y._2))
      .filter(x=>x._2._2>150)
      .map(x=>(x._1,(x._2._1/x._2._2,x._2._2)))
      .join(moviesRdd)
      .map(x=>(x._1,x._2._2,x._2._1._1,x._2._1._2))
      .sortBy(_._3,ascending = false,numPartitions = 1)
      .saveAsTextFile("/home/bigdata/countOut/out4")
      //.take(10).foreach(println(_))
    Thread.sleep(1000*60*2)
    sc.stop()
  }

}
```
测试：在idea中运行，输入参数为：/home/bigdata/ml-lm/movies.dat /home/bigdata/ml-lm/ratings.dat /home/bigdata/countOut/out5
idea设置参数方式：Run->Edit Configurations->Program arguments  
![alt text](images/image-200.png)  
点击+具栏的Run按钮运行程序  
![alt text](images/image-201.png)  
![alt text](images/image-202.png)  
##### 10.4.4 输入，输出路经的测试还需要hdfs文件进行测试
启动hdfs集群，并上传数据文件到hdfs。
命令：
```sh
hadooop fs -put ml-lm/

```
测试：在idea中运行，输入参数为："hdfs://master:9000/ml-lm/movies.dat" "hdfs://master:9000/ml-lm/ratings.dat" "hdfs://master:9000/countOut/out5"
运行结果：  
![alt text](images/image-203.png)  
#### 10.4.5 根据hadoop集群的资源，确定分区数，并修改代码，将numPartitions参数设置为合理的值
集群计算（worker上）cpu资源：3个节点，每个节点2核，共6核
根据程序，开始的两个计算分支：
分支1：
```java
val moviesRdd=sc.textFile(args(0))//("/home/bigdata/ml-lm/movies.dat")
      .map(_.split("::"))
      .map(x=>(x(0),x(1)))
```
分支2：
```java
sc.textFile("/home/bigdata/ml-lm/ratings.dat")
      .map(_.split("::"))
      .map(x=>(x(1),(x(2).toDouble,1.toDouble)))
      .reduceByKey((x,y)=>(x._1+y._1,x._2+y._2))
      .filter(x=>x._2._2>150)
      .map(x=>(x._1,(x._2._1/x._2._2,x._2._2)))
      .join(moviesRdd)
```
分支2在join前有5个步骤，还包括一个宽依赖计算；分支1有2个步骤，分支2的计算量超过分支1的2倍，因此，分支1的分区数设置为2,分区二设置为4
程序修改为：
```java
import org.apache.spark.{SparkConf, SparkContext}
object movieRatings10 {
  def main(args: Array[String]): Unit = {
    val conf=new SparkConf().setAppName("movieRatings10").setMaster("local[*]")
    val sc=new SparkContext(conf)
    val moviesRdd=sc.textFile(args(0),2)//("/home/bigdata/ml-lm/movies.dat")
      .map(_.split("::"))
      .repartition(2)
      .map(x=>(x(0),x(1)))

    //val countRatings=ratingsRdd.map(x=>(x._1,1.toDouble)).reduceByKey(_+_)
    sc.textFile(args(1),4)
      .map(_.split("::"))
      .repartition(4)
      .map(x=>(x(1),(x(2).toDouble,1.toDouble)))
      .reduceByKey((x,y)=>(x._1+y._1,x._2+y._2),4)
      .filter(x=>x._2._2>150)
      .map(x=>(x._1,(x._2._1/x._2._2,x._2._2)))
      .join(moviesRdd,6)
      .map(x=>(x._1,x._2._2,x._2._1._1,x._2._1._2))
      .sortBy(_._3,ascending = false,numPartitions = 6)
      .saveAsTextFile(args(2))//("/home/bigdata/countOut/out4")
      //.take(10).foreach(println(_))
    //Thread.sleep(1000*60*2)
    sc.stop()
  }

}
```  
#### 10.4.6 删除运行环境设置：setMaster("local[*]")，在submit时在指定
```java
import org.apache.spark.{SparkConf, SparkContext}
object movieRatings10 {
  def main(args: Array[String]): Unit = {
    val conf=new SparkConf().setAppName("movieRatings10")//.setMaster("local[*]")
    val sc=new SparkContext(conf)
    val moviesRdd=sc.textFile(args(0),2)//("/home/bigdata/ml-lm/movies.dat")
      .map(_.split("::"))
      .repartition(2)
      .map(x=>(x(0),x(1)))

    //val countRatings=ratingsRdd.map(x=>(x._1,1.toDouble)).reduceByKey(_+_)
    sc.textFile(args(1),4)
      .map(_.split("::"))
      .repartition(4)
      .map(x=>(x(1),(x(2).toDouble,1.toDouble)))
      .reduceByKey((x,y)=>(x._1+y._1,x._2+y._2),4)
      .filter(x=>x._2._2>150)
      .map(x=>(x._1,(x._2._1/x._2._2,x._2._2)))
      .join(moviesRdd,6)
      .map(x=>(x._1,x._2._2,x._2._1._1,x._2._1._2))
      .sortBy(_._3,ascending = false,numPartitions = 6)
      .saveAsTextFile(args(2))//("/home/bigdata/countOut/out4")
      //.take(10).foreach(println(_))
    //Thread.sleep(1000*60*2)
    sc.stop()
  }

}
```
#### 10.4.7 生成jar包
1）jar包设置：
1）在idea中，在project的setting中，选择Artifacts，添加jar包
![alt text](images/image-204.png)
对jar包进行瘦身
![alt text](images/image-205.png)
![alt text](images/image-206.png)
2）在idea中，生成jar包
菜单 ：Build->Build Artifacts->movieRatings10:jar->Build:
![alt text](images/image-207.png)
#### 10.4.8 submit到hadoop集群中运行
启动hadoop集群，上传数据文件到hdfs
配置spark：
修改spark-env.sh文件，添加HADOOP_CONF_DIR环境变量
```sh
# Options read in any cluster manager using HDFS
# - HADOOP_CONF_DIR, to point Spark towards Hadoop configuration files
export HADOOP_CONF_DIR=${HADOOP_HOME}/etc/hadoop
# Options read in YARN client/cluster mode
# - YARN_CONF_DIR, to point Spark towards YARN configuration files when you use YARN
export YARN_CONF_DIR=${HADOOP_HOME}/etc/hadoop

```  
![alt text](images/image-208.png) 
因为spark-submit命令太长，所以创建一个shell脚本，将spark-submit命令进行封装，方便运行。
```sh
spark-submit --master yarn --deploy-mode cluster --class movieRatings10 /home/bigdata/IdeaProjects/movieRatings10/out/artifacts/movieRatings10_jar/movieRatings10.jar "/ml-lm/movies.dat" "/ml-lm/ratings.dat" "/countOut/out10"

```
运行：
```sh
sh runJar.sh
```  
运行结果：
![alt text](images/image-209.png)  
![alt text](images/image-210.png)
![alt text](images/image-211.png)
![alt text](images/image-212.png)



## 11 遇见的问题及解决方案
### 问题1
#### 问题描述
在上课期间，我的电脑因为系统问题重装了。好在我提前备份了课程的虚拟机文件，但在系统恢复后，我重新打开虚拟机，发现集群完全无法工作。不仅无法连接外网，Master 节点和两个 Slave 节点之间也无法 ping 通，导致 SSH 免密和 HDFS 均不可用。
#### 原因分析
排查后发现，虚拟机的网络适配器设置在重装后被重置了，导致虚拟机的 IP 地址变成了自动获取（DHCP），这与我们集群配置文件（如 /etc/hosts 和 core-site.xml）中写死的静态 IP 不匹配。
#### 解决方法  
我重新检查了虚拟机的网络模式（NAT），并进入三台节点（master, slave0, slave1），手动修改了 /etc/netplan 下的配置文件。如下：
Master: 192.168.208.10
Slave0: 192.168.208.11
Slave1: 192.168.208.12
配置完成后执行 sudo netplan apply，网络通信终于恢复正常，集群也成功启动。
### 问题2
#### 问题描述 
在 IDEA 本地测试 movieRatings10 案例时程序运行完美，但当我按照流程将程序打成 Jar 包并上传至服务器，使用 spark-submit 提交到集群运行时，系统却疯狂报错
#### 原因分析 
运行模式不匹配，代码中硬编码了 .setMaster("local[*]")。在集群模式下，YARN 会接管资源调度，这种硬编码会导致冲突。
#### 解决办法
我修改了 Scala 代码，注释了 .setMaster("local[*]")，并且提交到集群运行成功

## 12 作业题1
代码如下：
```java
import org.apache.spark.{SparkConf, SparkContext}

object movieRatings10 {
  def main(args: Array[String]): Unit = {
    val conf = new SparkConf()
      .setAppName("movieRatings10")
      .setMaster("local[*]")

    val sc = new SparkContext(conf)

    // 读取数据
    val usersRdd = sc.textFile("/home/bigdata/ml-lm/users.dat")
      .map(_.split("::"))
      .map(x => (x(0), x(1)))  // (UserID, Gender)

    val ratingsRdd = sc.textFile("/home/bigdata/ml-lm/ratings.dat")
      .map(_.split("::"))
      .map(x => (x(0), (x(1), x(2).toDouble)))  // (UserID, (MovieID, Rating))

    val moviesRdd = sc.textFile("/home/bigdata/ml-lm/movies.dat")
      .map(_.split("::"))
      .map(x => (x(0), x(1)))  // (MovieID, Title)

    // 分析男性最喜欢的电影
    val maleFavorite = usersRdd.filter(_._2 == "M")
      .join(ratingsRdd)
      .map { case (userId, (gender, (movieId, rating))) =>
        (movieId, (rating, 1))
      }
      .reduceByKey((a, b) => (a._1 + b._1, a._2 + b._2))
      .mapValues { case (sum, count) => (sum / count, count) }
      .filter(_._2._2 >= 30)  // 至少有30次评分
      .join(moviesRdd)
      .map { case (movieId, ((avg, count), title)) =>
        (movieId, title, avg, count)
      }
      .sortBy(_._3, ascending = false)

    println("\n男性最喜欢的电影Top 10:")
    maleFavorite.take(10).foreach { case (id, title, avg, count) =>
      println(f"电影ID: $id%-8s 电影名: $title%-40s 平均分: $avg%.2f 评分次数: $count")
    }

    // 分析女性最喜欢的电影
    val femaleFavorite = usersRdd.filter(_._2 == "F")
      .join(ratingsRdd)
      .map { case (userId, (gender, (movieId, rating))) =>
        (movieId, (rating, 1))S
      }
      .reduceByKey((a, b) => (a._1 + b._1, a._2 + b._2))
      .mapValues { case (sum, count) => (sum / count, count) }
      .filter(_._2._2 >= 30)
      .join(moviesRdd)
      .map { case (movieId, ((avg, count), title)) =>
        (movieId, title, avg, count)
      }
      .sortBy(_._3, ascending = false)

    println("\n女性最喜欢的电影Top 10:")
    femaleFavSSSorite.take(10).foreach { case (id, title, avg, count) =>
      println(f"电影ID: $id%-8s 电影名: $title%-40s 平均分: $avg%.2f 评分次数: $count")
    }
    sc.stop()
  }
}

```
![alt text](images/image-213.png)
![alt text](images/image-215.png)
![alt text](images/image-216.png)

## 13 作业题2
代码如下：
```java
import org.apache.spark.{SparkConf, SparkContext}

object movieRatings10 {
  def main(args: Array[String]): Unit = {
    val conf = new SparkConf()
      .setAppName("ML-1M Quick Analysis")
      .setMaster("local[*]")
    val sc = new SparkContext(conf)
    // 1. 加载数据
    val users = sc.textFile("/home/xjzzz623/ml-1m/users.dat")
      .map(_.split("::"))
      .map(x => (x(0), x(1))) 
    val ratings = sc.textFile("/home/xjzzz623/ml-1m/ratings.dat")
      .map(_.split("::"))
      .map(x => (x(0), (x(1), x(2).toDouble))) 
    val movies = sc.textFile("/home/xjzzz623/ml-1m/movies.dat")
      .map(_.split("::"))
      .map(x => (x(0), (x(1), x(2)))) 
    // 方向1: 基本统计
    println("=== 方向1: 基本统计 ===")
    println(s"总用户数: ${users.count()}")
    println(s"总电影数: ${movies.count()}")
    println(s"总评分记录: ${ratings.count()}")
    // 方向2: 电影类型分析
    println("\n=== 方向2: 电影类型分析 ===")
    val genreAnalysis = movies.flatMap { case (movieId, (title, genres)) =>
        genres.split('|').map(genre => (movieId, genre))
      }
      .join(ratings.map { case (_, (movieId, rating)) => (movieId, rating) })
      .map { case (movieId, (genre, rating)) => (genre, (rating, 1)) }
      .reduceByKey((a, b) => (a._1 + b._1, a._2 + b._2))
      .mapValues { case (sum, count) => (sum / count, count) }
      .sortBy(_._2._1, false)

    println("最受欢迎的电影类型Top 5:")
    genreAnalysis.take(5).foreach { case (genre, (avg, count)) =>
      println(f"  $genre: 平均分$avg%.2f ($count 次评分)")
    }

    // 方向3: 用户评分行为分析
    println("\n=== 方向3: 用户评分行为分析 ===")

    // 每个用户的评分次数分布
    val userActivity = ratings.map { case (userId, _) => (userId, 1) }
      .reduceByKey(_ + _)
      .map(_._2)

    val totalUsers = userActivity.count()
    val avgRatingsPerUser = userActivity.mean()

    println(f"平均每个用户评分次数: $avgRatingsPerUser%.1f")

    // 用户评分次数分段统计
    val activityGroups = userActivity.map { count =>
        if (count <= 10) "低活跃用户(1-10次)"
        else if (count <= 100) "中等活跃用户(11-100次)"
        else "高活跃用户(100+次)"
      }
      .countByValue()

    println("用户活跃度分布:")
    activityGroups.toSeq.sortBy(_._1).foreach { case (group, count) =>
      val percentage = count.toDouble / totalUsers * 100
      println(f"  $group: $count 人 (${percentage}%.1f%%)")
    }

    sc.stop()
  }
}  
```
![alt text](images/image-214.png)
![alt text](images/image-217.png)
![alt text](images/image-218.png)
### 数据分析结果
#### 1. 基本统计数据
用户规模：6,040名用户,电影数量：3,883部电影,评分记录：1,000,209条评分记录,评分密度：平均每部电影有约257.5次评分  
#### 2. 电影类型分析结果
最受欢迎的电影类型Top 5（按平均评分）： 
  * Film-Noir（黑色电影）：平均分4.08（18,261次评分）
  * Documentary（纪录片）：平均分3.93（7,910次评分）
  * War（战争片）：平均分3.89（68,527次评分）
  * Drama（剧情片）：平均分3.77（354,529次评分）
  * Crime（犯罪片）：平均分3.71（79,541次评分）


#### 3. 用户评分行为分析结果
平均评分次数：每个用户平均评分165.6次
用户活跃度分布：
* 中等活跃用户（11-100次）：3,131人（51.8%）
* 高活跃用户（100+次）：2,909人（48.2%）
* 没有低活跃用户（1-10次）：0人
* 
***关键发现***：

用户参与度高：所有用户都至少评分11次以上
双峰分布：约一半用户评分11-100次，另一半用户评分超过100次
核心用户群体：近一半用户（48.2%）是重度用户，贡献了大量评分数据

***商业价值和推荐系统应用***
1. 内容策略建议
培育小众类型：投资Film-Noir和Documentary类型电影，吸引高质量用户
主推剧情片：Drama类型受众最广，适合大规模推广类型组合：可以考虑将小众高评分类型与大众类型结合（如Film-Noir + Crime）

2. 用户运营策略
用户分层明显：用户分为中等活跃和高活跃两类
  对高活跃用户：提供更个性化的长尾推荐
  对中等活跃用户：提供热门推荐和类型探索
  活跃度提升：所有用户都有一定参与度，可通过社交功能进一步提升活跃度

3. 数据质量评估
数据完整性好：所有电影都有足够评分，适合做推荐算法
评分偏差低：没有用户只评1-10分，说明用户认真参与
类型覆盖全：不同类型有足够数据支持分析
4. 推荐算法优化方向
类型偏好模型：用户对不同类型有不同评分标准
活跃度感知推荐：根据用户活跃度调整推荐策略
冷启动优化：基于类型相似性为新电影推荐
质量导向推荐：为高活跃用户推荐高质量小众电影

***结论总结***
ml-1m数据集质量很高,用户参与度强;数据完整,电影类型分析显示明显的类型偏好差异;用户行为分析揭示了两类用户群体;推荐系统可以基于类型和用户活跃度进行优化;这个分析为电影推荐系统、内容策略和用户运营提供了有价值的数据支持。

