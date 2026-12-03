# Risk-assessment
**NAME : VISHAL.C**

**REG.NO : 212224100062**

**EXPERIMENT 5**

**ASSET-ORIENTED RISK ASSESSMENT OF STORAGE ASSETS IN AWS AND AZURE**

**Objective**

To identify storage assets in AWS S3 and Microsoft Azure Blob Storage, identify possible vulnerabilities and threats, and assess their likelihood, impact, and 
risk level.



**1. Software / Cloud Services Required**

•	AWS Account 

•	Microsoft Azure Account 

•	Web Browser 

•	Internet Connection

Cloud Services Used

Cloud Platform	Storage Service

AWS	Amazon S3

Microsoft Azure	Azure Blob Storage

PART A — AWS S3 STORAGE ASSESSMENT

Step 1: Login to AWS

1.	Open the AWS Management Console. 

2.	Sign in using your AWS account. 

3.	Search for S3. 

4.	Select Amazon S3. 



Step 2: Select the S3 Bucket

1.	Click Buckets. 

2.	Select the S3 bucket created in the previous experiment. 

3.	Record: 

o	Bucket name 

o	AWS Region 

o	Number/type of objects 
<img width="1041" height="443" alt="image" src="https://github.com/user-attachments/assets/8cd5a486-ff27-499a-874c-01f9eefc4ba1" />






Step 3: Check Block Public Access

1.	Open the S3 bucket. 

2.	Select Permissions. 

3.	Locate Block public access (bucket settings). 

4.	Check Block all public access. 

Record:

•	ON → Secure configuration 

•	OFF → Potential public-access risk 

<img width="1063" height="461" alt="image" src="https://github.com/user-attachments/assets/9b9c7035-5612-4412-ad9f-3e9eeb0ebf7d" />



Step 4: Check Bucket Versioning

1.	Select the Properties tab. 

2.	Locate Bucket Versioning. 

3.	Record whether it is: 

o	Enabled 

o	Disabled 

Security purpose

Versioning helps recover previous versions of objects after accidental deletion or modification.

<img width="1048" height="461" alt="image" src="https://github.com/user-attachments/assets/9471458c-9c29-4551-b486-b3e1c4527a62" />


Step 5: Check Default Encryption

1.	Stay in the Properties tab. 

2.	Locate Default encryption. 

3.	Record the encryption type. 

Possible configurations include:

•	SSE-S3 

•	SSE-KMS 

•	DSSE-KMS 

Security purpose

Encryption protects stored data from unauthorized disclosure.
<img width="1053" height="485" alt="image" src="https://github.com/user-attachments/assets/119b41cd-fc7b-43d5-9396-c5a0739c886c" />

Step 6: Check Bucket Policy

1.	Select Permissions. 

2.	Locate Bucket policy. 

3.	Check whether a bucket policy exists. 

Record:

•	Policy exists 

•	No policy 

Note

A missing bucket policy is not automatically a vulnerability. Access may be controlled through IAM and other AWS security mechanisms.

<img width="1046" height="501" alt="image" src="https://github.com/user-attachments/assets/6a561647-e3e8-4a48-89db-285c19141068" />


Step 7: Check Object Ownership and ACL

1.	In Permissions, locate Object Ownership. 
2.	Record the current configuration. 

A common secure configuration is:

Bucket owner enforced

This means:

•	ACLs are disabled. 

•	Objects are owned by the bucket owner. 

•	Access is controlled using policies. 

<img width="1033" height="487" alt="image" src="https://github.com/user-attachments/assets/1f58f4c9-6217-491b-aa9a-a22b46442519" />



Step 8: Check Server Access Logging

1.	Go to Properties. 

2.	Locate Server access logging. 

3.	Record whether it is: 

o	Enabled 

o	Disabled 

Security purpose

Logging helps investigate suspicious or unauthorized access to the bucket.

<img width="1071" height="498" alt="image" src="https://github.com/user-attachments/assets/aad57331-b02c-4d12-aa4e-30f5d169c757" />

**PART B — AWS RISK ASSESSMENT**

After checking the S3 configuration, identify possible vulnerabilities and threats.

**Risk Formula**

Risk Score = Likelihood × Impact

Use the following scale.

**Likelihood**

<img width="190" height="207" alt="image" src="https://github.com/user-attachments/assets/f04a085e-1253-44bd-8d58-115383ff5917" />

**Sample AWS Risk Assessment**

<img width="822" height="267" alt="image" src="https://github.com/user-attachments/assets/47a1498b-91f9-49fb-84cf-a6a17640ccc9" />

<img width="806" height="312" alt="image" src="https://github.com/user-attachments/assets/c38037f7-66b5-4872-bb60-36289a0836b0" />



**RESULT**

The storage assets in AWS S3 were identified and analyzed. Various security configurations, vulnerabilities, threats, likelihood, and impacts were evaluated. Risk scores were calculated using the Likelihood × Impact method, and appropriate security mitigation measures were recommended.













