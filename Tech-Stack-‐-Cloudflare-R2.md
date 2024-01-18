What is Cloudflare R2?
---
R2 is Cloudflare’s cloud storage service for unstructured data.
It is S3-compatible (compatible with AWS S3 API).

Use Cases
---
R2's use cases include, but are not limited to the following:
- Cloud storage for web content
- Data lakes
- Cloud storage output for large batch processes

Why use R2?
### Egress fees
Other object storage vendors (like AWS) charge Egress fees.
Egress traffic refers to accessing data stored in an S3 bucket:
- downloading files from an S3 bucket
- streaming media hosted on an S3 bucket
- distributing content hosted on an S3 bucket

There are multiple sources of Egress traffic, making it hard to track.
This can often lead to unexpected costs for clients.

Cloudflare R2 **does not** charge egress fees, making it a popular S3-compatible storage solution.

### Cost comparison to AWS S3
S3 pricing information obtained from https://aws.amazon.com/s3/pricing/

R2 pricing information obtained from https://developers.cloudflare.com/r2/pricing/

#### AWS S3 storage costs:

![image](https://github.com/humphd/osd700-winter-2024/assets/78163326/0ac45105-1b7b-48a3-a5da-65f20ccf8cf8)

#### R2 storage costs:

![image](https://github.com/humphd/osd700-winter-2024/assets/78163326/f7cace41-fb67-4373-9189-e2d46a244506)

#### AWS S3 egress fees:

![image](https://github.com/humphd/osd700-winter-2024/assets/78163326/4f166f89-0489-40a7-b283-506641418ea8)

#### R2 egress fees: **None!**

R2 already has cheaper storage rates than S3 standard, but also charges no egress fees.

### Uses in ChatCraft
ChatCraft uses Cloudflare R2 buckets.

During development, a local version of Cloudflare can be launched (along with other backend services) using the following command:
```bash
pnpm dev-functions
```

## More information
More information on Cloudflare R2 can be found on the [Cloudflare R2 docs](https://developers.cloudflare.com/r2/get-started/)