{
  "AWSTemplateFormatVersion": "2010-09-09",
  "Description": "Server in AWS",
  "Parameters": {
    "Environment": {
      "Description": "Specify dev, uat or prod environment",
      "Default": "Poc",
      "AllowedValues": [
        "dev",
        "uat",
        "prod",
        "Poc",
        "Stage"
      ],
      "Type": "String"
    },
    "DBInstanceServerInstanceType": {
      "Description": "Windows server instance size",
      "Default": "t1.micro",
      "AllowedValues": [
        "t2.large",
        "t1.micro",
        "m1.small",
        "m1.medium",
        "m1.large",
        "m4.large"
      ],
      "Type": "String"
    },
    "DBInstanceServer2SubnetId": {
      "Description": "SubnetId  Virtual Private Cloud (VPC)",
      "Type": "String",
      "Default": "subnet-2128190b",
      "AllowedValues": [
        "subnet-2128190b"
      ]
    },
    "DBInstanceServerRole": {
      "Description": "Role",
      "Type": "String",
      "Default": "S3BucketCreation-AppServerRootRole-137F2Y6V81H7B"
    },
    "AvailabilityZoneDB2": {
      "Description": "AvailabilityZone",
      "Default": "us-east-1c",
      "AllowedValues": [
        "us-east-1c"
      ],
      "Type": "String"
    },
    "VpcId": {
      "Type": "String",
      "Description": "Your Virtual Private Cloud ID(VPC)",
      "Default": "vpc-8e8714e9"
    },
    "DBInstanceServerAMI": {
      "Description": "Win2012 R2 - 60Gig Windows Server AMI",
      "Default": "ami-507b0647",
      "AllowedValues": [
        "ami-507b0647"
      ],
      "Type": "String"
    },
    "Ebsoption": {
      "Description": "Details Ebs Optimization",
      "Type": "String",
      "Default": "false",
      "AllowedValues": [
        "true",
        "false"
      ]
    },
    "Keypair": {
      "Description": "Key Pair for servers",
      "Default": "Poc-us",
      "Type": "String"
    },
    "DBInstanceServerSG": {
      "Description": "DB Security group ID ",
      "Default": "sg-6fa0ae14",
      "Type": "String"
    },
    "DBInstanceVolumeSize": {
      "Description": " Specify New drive1 volume size, enter just number, units are in GiBs  ",
      "Default": "20",
      "Type": "String"
    },
    "IAMRole": {
      "Description": "IAM  Role",
      "Default": "S3BucketCreation-AppServerRootRole-137F2Y6V81H7B",
      "Type": "String"
    }
  },
  "Mappings": {
    "RegionMap": {
      "eu-west-1": {
        "VpcId": "vpc-8e8714e9",
        "Keypair": "Poc-usu"
      }
    }
  },
  "Resources": {
    "DBInstanceServer2": {
      "Type": "AWS::EC2::Instance",

        }
      },
      "Properties": {
        "InstanceType": {
          "Ref": "DBInstanceServerInstanceType"
        },
        "AvailabilityZone": {
          "Ref": "AvailabilityZoneDB2"
        },
        "IamInstanceProfile": {
          "Ref": "IAMRole"
        },
        "ImageId": {
          "Ref": "DBInstanceServerAMI"
        },
        "SecurityGroupIds": [
          {
            "Ref": "DBInstanceServerSG"
          }
        ],
        "SubnetId": {
          "Ref": "DBInstanceServer2SubnetId"
        },
        "KeyName": {
          "Ref": "Keypair"
        },
        "EbsOptimized": {
          "Ref": "Ebsoption"
        },
        "Volumes": [
          {
            "VolumeId": {
              "Ref": "DBInstanceServer2Disk1"
            },
            "Device": "/dev/xvda"
          }
        ],
        "BlockDeviceMappings": [
          {
            "DeviceName": "/dev/sda1",
            "Ebs": {
              "VolumeSize": "10",
              "VolumeType": "gp2"
            }
          }
        ]

    }

  },
  "DBInstanceServer2Disk1": {
      "Type": "AWS::EC2::Volume",
      "Properties": {
        "AvailabilityZone": {
          "Ref": "AvailabilityZoneDB2"
        },
        "VolumeSize": "8",
        "VolumeType": "gp2"
      }
    }
  },
  "Outputs": {
    "InstanceId1": {
      "Description": "InstanceId of the newly created DB2 EC2 instance",
      "Value": {
        "Ref": "DBInstanceServer2"
      }
    }
  }
}
