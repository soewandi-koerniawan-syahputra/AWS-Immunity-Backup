Immunity Backup

The Immunity Backup project consists of two main components:

	1. AWS Backup – Provides automated backups for both main and secondary AWS account with monthly reporting to ensure data resilience.

	2. AWS DataSync – Transfers data to a secondary AWS account for added security in case the primary account is compromised. DynamoDB, Lambda, and SNS are used to manage synchronization and generate automatic weekly reports for users.