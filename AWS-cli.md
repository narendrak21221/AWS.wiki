AWS → Security Credentials → Access Keys → Create New Access Key →

[root@localhost ~]# curl "https://bootstrap.pypa.io/get-pip.py" -o "get-pip.py"

% Total % Received % Xferd Average Speed Time Time Time Current

Dload Upload Total Spent Left Speed

100 1488k 100 1488k 0 0 746k 0 0:00:01 0:00:01 --:--:-- 747k

[root@localhost ~]# python get-pip.py

Collecting pip

Downloading pip-8.1.2-py2.py3-none-any.whl (1.2MB)

100% |████████████████████████████████| 1.2MB 709kB/s

Collecting wheel

Downloading wheel-0.29.0-py2.py3-none-any.whl (66kB)

100% |████████████████████████████████| 71kB 5.6MB/s

Installing collected packages: pip, wheel

Successfully installed pip-8.1.2 wheel-0.29.0

[root@localhost ~]# pip install awscli

Collecting awscli

Downloading awscli-1.11.2-py2.py3-none-any.whl (1.0MB)

100% |████████████████████████████████| 1.0MB 906kB/s

Collecting s3transfer<0.2.0,>=0.1.5 (from awscli)

Downloading s3transfer-0.1.7-py2.py3-none-any.whl (53kB)

100% |████████████████████████████████| 61kB 2.8MB/s

Collecting botocore==1.4.60 (from awscli)

Downloading botocore-1.4.60-py2.py3-none-any.whl (2.7MB)

100% |████████████████████████████████| 2.7MB 407kB/s

Collecting rsa<=3.5.0,>=3.1.2 (from awscli)

Downloading rsa-3.4.2-py2.py3-none-any.whl (46kB)

100% |████████████████████████████████| 51kB 4.5MB/s

Collecting colorama<=0.3.7,>=0.2.5 (from awscli)

Downloading colorama-0.3.7-py2.py3-none-any.whl

Collecting docutils>=0.10 (from awscli)

Downloading docutils-0.12.tar.gz (1.6MB)

100% |████████████████████████████████| 1.6MB 625kB/s

Collecting futures<4.0.0,>=2.2.0; python_version == "2.6" or python_version == "2.7" (from

s3transfer<0.2.0,>=0.1.5->awscli)

Downloading futures-3.0.5-py2-none-any.whl

Requirement already satisfied (use --upgrade to upgrade): python-dateutil<3.0.0,>=2.1 in

/usr/lib/python2.7/site-packages (from botocore==1.4.60->awscli)

Collecting jmespath<1.0.0,>=0.7.1 (from botocore==1.4.60->awscli)

Downloading jmespath-0.9.0-py2.py3-none-any.whl

Requirement already satisfied (use --upgrade to upgrade): pyasn1>=0.1.3 in /usr/lib/python2.7/site-
packages (from rsa<=3.5.0,>=3.1.2->awscli)

Requirement already satisfied (use --upgrade to upgrade): six>=1.5 in /usr/lib/python2.7/site-packages

(from python-dateutil<3.0.0,>=2.1->botocore==1.4.60->awscli)

Building wheels for collected packages: docutils

Running setup.py bdist_wheel for docutils ... done

Stored in directory:

/root/.cache/pip/wheels/db/de/bd/b99b1e12d321fbc950766c58894c6576b1a73ae3131b29a151

Successfully built docutils

Installing collected packages: jmespath, docutils, botocore, futures, s3transfer, rsa, colorama, awscli

Found existing installation: futures 2.1.6

Uninstalling futures-2.1.6:

Successfully uninstalled futures-2.1.6

Successfully installed awscli-1.11.2 botocore-1.4.60 colorama-0.3.7 docutils-0.12 futures-3.0.5

jmespath-0.9.0 rsa-3.4.2 s3transfer-0.1.7

[root@localhost ~]#

[root@localhost ~]# aws configure

AWS Access Key ID [None]: AKIAJCDTMQDTEPXT5XXZHA

AWS Secret Access Key [None]: xbn3JxLWYUmDp5gtidMsKclvUxvwH4Ep306+9/tWyx

Default region name [None]: us-east-1

Default output format [None]: json

[root@localhost ~]# aws ec2 create-security-group --group-name test-sg --description "For Launching

Instance through CLI in EC2"

{

"GroupId": "sg-29b59f53"

}

[root@localhost ~]# aws ec2 authorize-security-group-ingress --group-name test-sg --protocol tcp --

port 22 --cidr 0.0.0.0/0

[root@localhost ~]# aws ec2 create-key-pair --key-name test-key --query 'KeyMaterial' --output text >

test-key.pem

[root@localhost ~]# chmod 400 test-key.pem

[root@localhost ~]# ls -l test-key.pem

-r--------. 1 root root 1675 Oct 8 10:10 test-key.pem

[root@localhost ~]# aws ec2 run-instances --image-id ami-775c9b1a --security-group-ids sg-

29b59f53 --count 1 --instance-type t2.micro --key-name test-key --query 'Instances[0].InstanceId'

"i-36afb707"

[root@localhost ~]# aws ec2 describe-instances --instance-ids i-36afb707 --query

'Reservations[0].Instances[0].PublicIpAddress'

"54.159.87.126"

[root@localhost ~]# ssh -i test-key.pem fedora@54.159.87.126

The authenticity of host '54.159.87.126 (54.159.87.126)' can't be established.

ECDSA key fingerprint is SHA256:mWiOUvJCcK1Rc4y4wsh0HuesutgfuuMuPTwph8EaTqo.

Are you sure you want to continue connecting (yes/no)? yes

Warning: Permanently added '54.159.87.126' (ECDSA) to the list of known hosts.

[fedora@ip-172-31-61-229 ~]$

[fedora@ip-172-31-61-229 ~]$ hostname

ip-172-31-61-229.ec2.internal

[fedora@ip-172-31-61-229 ~]$

[fedora@ip-172-31-61-229 ~]$ uname -a

Linux ip-172-31-61-229.ec2.internal 4.5.5-300.fc24.x86_64 #1 SMP Thu May 19 13:05:32 UTC 2016

x86_64 x86_64 x86_64 GNU/Linux

[fedora@ip-172-31-61-229 ~]$

[fedora@ip-172-31-61-229 ~]$ exit

logout

Connection to 54.159.87.126 closed.

[root@localhost ~]#

Other Tasks:

Create EBS Volume of Size 8 GB

aws ec2 create-volume --size 8 --region us-east-1 --availability-zone us-east-1a --volume-type gp2

Attach EBS

aws ec2 attach-volume --volume-id <Volume_ID> --instance-id <Instance_ID> --device /dev/sdb

Tag name

aws ec2 create-tags --resources <Instance_ID> --tags Key=Name,Value=test

snapshot of attached EBS vol every night using AWS CLI (We can place below line in a script which

executes every night or we can use Cloud Watch)

aws ec2 create-snapshot --volume-id <Volume_ID> --description "Volume Snapshot CLI"

Attach aprivate fixed IP

aws ec2 assign-private-ip-addresses --network-interface-id <Network_Interface_ID> --private-ip-
addresses <Private_IP>

or

aws ec2 assign-private-ip-addresses --network-interface-id <Network_Interface_ID> --secondary-
private-ip-address-count 2