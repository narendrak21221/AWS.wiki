{
  "AWSTemplateFormatVersion": "2010-09-09",
  "Description": "web instnace",
  "Parameters": {
    "WebServerInstanceType": {
      "Description": "Linux server instance size",
      "Default": "t2.micro",
      "AllowedValues": [
        "m3.medium",
        "m3.large",
        "t2.micro",
        "cg1.4xlarge"
      ],
      "Type": "String"
    },
    "WebServer1SubnetId": {
      "Description": "SubnetId your Virtual Private Cloud (VPC)",
      "Type": "String",
      "Default": "subnet-2128190b",
      "AllowedValues": [
        "subnet-2128190b"
      ]
    },
    "WebServer1Role": {
      "Description": "Role",
      "Type": "String",
      "Default": "ec2-profile"
    },
    "ServerName": {
      "Description": "Server Name",
      "Type": "String",
      "Default": "Test Instance"
    },
    "AvailabilityZoneWeb1": {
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
    "WebServerAMI": {
      "Description": "RH6.7 Linux Server Base AMI",
      "Default": " ami-2051294a",
      "AllowedValues": [
        " ami-2051294a"
      ],
      "Type": "String"
    },
    "Keypair": {
      "Description": "Key Pair for servers",
      "Default": "Poc-us",
      "Type": "String"
    },
    "WebServerSG": {
      "Description": "Web Security group ID ",
      "Default": "sg-6fa0ae14",
      "Type": "String"
    },
    "WebVolumeSize": {
      "Description": " Specify New drive1 volume size, enter just number, units are in GiBs  ",
      "Default": "8",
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
    }
  },
  "Resources": {
         "WebServer1": {
             "Type": "AWS::EC2::Instance",
             "Properties": {
               "InstanceType": {
                 "Ref": "WebServerInstanceType"
                   },
               "AvailabilityZone": {
                  "Ref": "AvailabilityZoneWeb1"
                   },
               "ImageId": {
                     "Ref": "WebServerAMI"
        },
               "SecurityGroupIds": [
          {
            "Ref": "WebServerSG"
          }
        ],
               "SubnetId": {
          "Ref": "WebServer1SubnetId"
        },
               "KeyName": {
          "Ref": "Keypair"
        },
               "Volumes": [
          {
            "VolumeId": {
              "Ref": "WebServer1Disk1"
            },
            "Device": "/dev/xvdcb"
          }
        ],
               "BlockDeviceMappings": [
          {
            "DeviceName": "/dev/sda1",
            "Ebs": {
              "VolumeSize": "10"
            }
          }
        ]
      }
    },
         "WebServer1Disk1": {
      "Type": "AWS::EC2::Volume",
      "Properties": {
        "AvailabilityZone": {
          "Ref": "AvailabilityZoneWeb1"
        },
        "Size": "8",
        "VolumeType": "gp2"
      }
    }
  }

}