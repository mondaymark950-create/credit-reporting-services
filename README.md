# Credit Reporting Services

Decentralized credit reporting system built on Stacks blockchain. Handles credit file creation, information reporting, score updates, and consumer dispute resolution.

The contract enables credit reporting agencies to maintain consumer credit files on-chain with transparent scoring and comprehensive dispute mechanisms. Credit scores are capped at 850 (standard FICO range) with validation built into score calculation functions.

Primary Functions:
- Create credit files for consumers with initial scoring
- Report credit information from creditors and lenders
- Calculate and update credit scores based on reported data
- Process consumer disputes on reported information
- Manage file lifecycle with status tracking

Consumers can file disputes directly on their credit files when they identify inaccurate information. The contract validates that only the credit file subject can initiate disputes, while bureau administrators handle resolution. All updates are timestamped using block height for chronological accuracy.
