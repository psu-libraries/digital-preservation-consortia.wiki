##Getting Started

In order to deposit content in APTrust, you will need the following:

* Bagging utility, such as bagit.py
* Custom tag file for the APTrust bag: [aptrust-info.txt](https://github.com/psu-libraries/digital-preservation-consortia/blob/master/aptrust-info.txt)
* Amazon Web Service Command Line Tools -- Ingesting to APTrust requires the installation and use of Amazon Web Services’ Command Line Interface (CLI) tools. For more information on installing and configuring the tools, follow the guide at: http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html. In order to use AWS CLI for APTrust, you will also need AWS keys. Contact support@aptrust.org.
* Permissions to: APTrust AWS server at: http://repository.aptrust.org 

##Bagging

APTrust requires specific bag configurations. Please review the full documentation at: https://sites.google.com/a/aptrust.org/member-wiki/basic-operations/bagging. Following are some of the most important aspects of constructing a valid APTrust bag:

* "psu.edu." must be appended to the beginning of the bag name
* Bags must be tarred
* Bags must contain a custom [aptrust-info.txt](https://github.com/psu-libraries/digital-preservation-consortia/blob/master/aptrust-info.txt) tag file
* Bag size limit is 250 GB

Tarring from the command line:
      tar cvf [bag name].tar [path_to_bag_directory]/

For invoking the BagIt python script (bagit.py) to create a valid APTrust bag, the following command can be used:

    bagit.py --source-organization 'Pennsylvania State University Libraries' --organization-address '501 Paterno Library, University Park, PA 16802-1812' --contact-name '[your name]' --internal-sender-description '[Collection Title]' --internal-sender-identifier '[Collection Identifier]' --bag-count '1 of 1' /[directory name here]

For validating the bag using APTrust scripts

    Visit https://sites.google.com/a/aptrust.org/member-wiki/partner-tools for the needed scripts.

##Ingest

Full documentation on ingest can be found at: https://sites.google.com/a/aptrust.org/member-wiki/basic-operations/ingest. 

Basic command for sending a bag to APTrust through Amazon is: 
      aws s3 cp [tarred bag name] s3://aptrust.receiving.psu.edu/[tarred bag name]

##Deletion

Full documentation on deletion can be found at: https://sites.google.com/a/aptrust.org/member-wiki/basic-operations/deletion

##Restoration

Full documentation on restoration can be found at: https://sites.google.com/a/aptrust.org/member-wiki/basic-operations/restoration. 

##Additional Resources

* Member wiki: https://sites.google.com/a/aptrust.org/member-wiki/home
* Google Group: https://groups.google.com/forum/#!forum/aptrust-community
