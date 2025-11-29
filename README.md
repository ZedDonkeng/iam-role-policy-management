# IAM Role & Policy Management

Secure AWS resources using IAM policies with least-privilege access principles.

## Overview

This project demonstrates how to implement secure access control in AWS using Identity and Access Management (IAM). It covers creating IAM users, roles, and custom policies to enforce security best practices.

## Architecture

- **IAM User**: Programmatic access with custom policies
- **IAM Role**: Service-linked role for EC2 instances
- **Custom Policy**: S3 read-only access policy
- **EC2 Integration**: Role assignment for secure service access

## Prerequisites

- AWS Account
- AWS CLI installed and configured
- Basic understanding of AWS IAM concepts

## Implementation Steps

### 1. Create IAM User
```bash
# Using AWS CLI
aws iam create-user --user-name demo-user
aws iam create-access-key --user-name demo-user
```

### 2. Create Custom IAM Policy

Use the policy defined in `policies/s3-readonly-policy.json`:
```bash
aws iam create-policy \
  --policy-name S3ReadOnlyPolicy \
  --policy-document file://policies/s3-readonly-policy.json
```

### 3. Create IAM Role
```bash
# Create role
aws iam create-role \
  --role-name S3ReadOnlyRole \
  --assume-role-policy-document file://trust-policy.json

# Attach policy to role
aws iam attach-role-policy \
  --role-name S3ReadOnlyRole \
  --policy-arn arn:aws:iam::ACCOUNT_ID:policy/S3ReadOnlyPolicy
```

### 4. Assign Role to EC2 Instance
```bash
aws ec2 associate-iam-instance-profile \
  --instance-id i-1234567890abcdef0 \
  --iam-instance-profile Name=S3ReadOnlyRole
```

### 5. Verify Access

Run the verification script:
```bash
chmod +x scripts/verify-access.sh
./scripts/verify-access.sh
```

## Security Best Practices

✅ **Least Privilege**: Grant only necessary permissions  
✅ **No Hardcoded Credentials**: Use IAM roles for EC2  
✅ **Policy Validation**: Test both allowed and denied actions  
✅ **Regular Audits**: Review IAM policies periodically  

## Testing

Expected results:
- ✅ `aws s3 ls s3://example-bucket` - Success
- ❌ `aws s3 rm s3://example-bucket/file.txt` - Access Denied

## Cleanup

To remove resources:
```bash
# Detach policy from role
aws iam detach-role-policy --role-name S3ReadOnlyRole --policy-arn POLICY_ARN

# Delete role
aws iam delete-role --role-name S3ReadOnlyRole

# Delete policy
aws iam delete-policy --policy-arn POLICY_ARN
```

## Learning Outcomes

- Understanding IAM roles vs users vs policies
- Implementing least-privilege access control
- Securing AWS resources with custom policies
- Service-to-service authentication using IAM roles

## Resources

- [AWS IAM Documentation](https://docs.aws.amazon.com/iam/)
- [IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [IAM Policy Examples](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html)

## License

MIT License - feel free to use this project for learning purposes.

## Author

Your Name - [GitHub Profile](https://github.com/yourusername)
