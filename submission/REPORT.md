# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Nguyễn Minh Phương – 2A202603997 |
| Cloud và cách triển khai | AWS – AWS CLI + CloudFormation trên Ubuntu Linux |
| Tên lab và Region | `day16-2a202603997-cli` – `us-east-1` |
| Release, provider và model | `v1` (ban đầu và sau rollback), `openai`, `gpt-4.1-mini` |
| Image digest | `sha256:3e86d45257d96a0eda7313b51b16e23b87f354f471d2627c031d3f68fc16023a` |
| Ngày thực hiện | 30/11/2026 (UTC+7) |

## Deploy và kiểm chứng API

### CP1 – Deploy

Sử dụng Docker Buildx để build image Linux/AMD64, Amazon ECR để lưu trữ image và AWS CloudFormation để quản lý hạ tầng. Chatbot chạy dưới dạng ECS Service `chatbot` trên AWS Fargate.

Lệnh triển khai:

```bash
./aws/lab.sh deploy v1
```

Kết quả terminal (`03-deploy-v1.txt`):

```text
Waiting for changeset to be created..

No changes to deploy. Stack day16-2a202603997-cli is up to date
Deployed v1 (sha256:3e86d45257d96a0eda7313b51b16e23b87f354f471d2627c031d3f68fc16023a). Run aws/lab.sh endpoint to get the task URL.
```

Kiểm tra image trên ECR:

```bash
aws ecr describe-images --repository-name "$LAB_NAME" \
  --image-ids imageTag=v1 \
  --query 'imageDetails[0].{Tags:imageTags,Digest:imageDigest}' --output json
```

Kết quả (`04-image-digest.txt`):

```json
{
    "Tags": [
        "v1"
    ],
    "Digest": "sha256:3e86d45257d96a0eda7313b51b16e23b87f354f471d2627c031d3f68fc16023a"
}
```

Stack đã tồn tại và không có thay đổi tại lần deploy v1 được lưu lại. Script xác nhận deploy sau khi chờ ECS Service ổn định. Các phản hồi API và log ECS ở phần dưới xác nhận ứng dụng thực sự chạy trên cloud.

### CP2 – Verify

Lệnh kiểm chứng:

```bash
./aws/lab.sh verify
```

Kết quả thực tế (`06-verify-v1.txt`):

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gpt-4.1-mini", "provider": "openai", "request_id": "00933534af264be0876911bf16d07e24", "reply": "Theo ghi chú Day 16, triển khai chatbot trên cloud bao gồm các bước chính như sau: \n- Lưu trữ ảnh container trên ECR (Elastic Container Registry)\n- Sử dụng ECS (Elastic Container Service) để lên lịch và quản lý service\n- Dùng Fargate cung cấp tài nguyên tính toán (compute)\n- Gửi log về CloudWatch để theo dõi và ghi nhận\n\nBạn muốn biết cụ thể hơn về bước nào không?"}
```

| API | Kết quả |
| --- | --- |
| `GET /healthz` | HTTP 200, status `ok` |
| `GET /version` | HTTP 200, release `v1`, provider `openai`, model `gpt-4.1-mini` |
| `POST /chat` | HTTP 200, có câu trả lời thực tế và request ID |

CloudWatch ghi nhận cả ba request lúc 12:25 UTC ngày 30/11/2026. Câu trả lời nêu đúng vai trò của ECR, ECS, Fargate và CloudWatch, xác nhận chatbot hoạt động với LLM đã chọn.

## Đối chiếu log

### CP3 – CloudWatch Logs

Lệnh lấy và lọc log:

```bash
./aws/lab.sh logs
```

Dòng log khớp với request từ `DAY16_SMOKE` (`08-matched-request.txt`):

```text
2026-11-30T12:25:38.916000+00:00 ecs/chatbot/098c7b072d3249dda4e5187a8ca80048 INFO:     chat_ok request_id=00933534af264be0876911bf16d07e24 version=v1 latency_ms=3834 tool_calls=1
```

| Trường | Giá trị |
| --- | --- |
| CloudWatch Log Group | `/ecs/day16-2a202603997-cli` |
| Event | `chat_ok` |
| Request ID trong response | `00933534af264be0876911bf16d07e24` |
| Request ID trong log | `00933534af264be0876911bf16d07e24` |
| Release | `v1` |
| Latency | 3834 ms |
| Tool calls | 1 |
| Thời điểm log (UTC) | 2026-11-30 12:25:38.916 |

Request ID và release khớp hoàn toàn giữa response và log. `tool_calls=1` xác nhận agent đã thực hiện một lần gọi công cụ trong quá trình trả lời. Đây là bằng chứng liên kết một request thực tế với quá trình xử lý trên ECS Fargate.

## Danh tính, đường request và secret

### Danh tính deploy và runtime

- **Deployment identity:** IAM User `day16-2a202603997`, được sử dụng qua AWS CLI trên Linux. Danh tính này thực hiện các thao tác triển khai, cập nhật và thu hồi tài nguyên trong phạm vi quyền được cấp.
- **Runtime identity:** ECS Task Execution Role do CloudFormation tạo, được ECS Tasks assume để pull image từ ECR, chuyển log đến CloudWatch và đọc secret được chỉ định bằng quyền `secretsmanager:GetSecretValue`. Đây không phải IAM User dùng trên máy Linux. Ứng dụng không cần Task Role riêng để gọi OpenAI qua HTTPS trong kiến trúc lab này.

### Đường đi của request

```text
Linux client (curl / smoke.py)
    |
    | HTTP TCP 8080
    v
Internet Gateway / Public IP của ECS Task
    |
    v
VPC / Public Subnet / Security Group
    |
    v
ECS Fargate Task - chatbot
    |                       |
    | HTTPS TCP 443         | awslogs
    v                       v
OpenAI API              CloudWatch Logs
```

Theo cấu hình `aws/infra.yaml`, ECS Task có public IP và sử dụng mạng `awsvpc`. Security Group chỉ mở inbound TCP 8080 từ IPv4 `/32` của học viên và cho phép outbound TCP 443. ECS Service duy trì một task với 0,25 vCPU và 512 MiB RAM. Endpoint HTTP trực tiếp phù hợp cho phạm vi thử nghiệm của lab, không phải cấu hình production.

### Quản lý secret

API key OpenAI được lưu trong AWS Secrets Manager dưới tên `day16/day16-2a202603997-cli/llm-api-key/openai`. ARN của secret được truyền thông qua `AWS_LLM_SECRET_ARN`. Khi task khởi động, ECS sử dụng Task Execution Role để lấy secret và inject vào biến môi trường `LLM_API_KEY` của container. Không đưa giá trị key vào Docker image, mã nguồn, log hoặc báo cáo.

ECR lưu image theo digest bất biến; ECS Task Definition tham chiếu image bằng digest, đồng thời truyền release qua biến môi trường `APP_VERSION`.

## Dọn tài nguyên

### CP4 – Cleanup

Cloud: AWS; phương thức: CLI; Region: `us-east-1`; tên lab: `day16-2a202603997-cli`.

Sau khi lưu bằng chứng deploy, verify và log, thực hiện lệnh:

```bash
./aws/lab.sh destroy
```

Kết quả cuối cùng (`14-destroy.txt`):

```text
cleanup_ok lab=day16-2a202603997-cli
```

Theo script, dòng xác nhận trên chỉ xuất hiện sau khi CloudFormation Stack đã không còn tồn tại và bước kiểm tra/dọn SSM Parameter Store của lượt chạy đã hoàn tất.

Tiếp tục lên lịch xóa secret tự tạo:

```bash
aws secretsmanager delete-secret \
  --region "$AWS_REGION" \
  --secret-id "$AWS_LLM_SECRET_ARN"
```

Kết quả thực tế (`15-delete-secret.txt`, đã che thông tin tài khoản và hậu tố ARN):

```json
{
    "ARN": "arn:aws:secretsmanager:us-east-1:[REDACTED]:secret:day16/day16-2a202603997-cli/llm-api-key/openai-[REDACTED]",
    "Name": "day16/day16-2a202603997-cli/llm-api-key/openai",
    "DeletionDate": "2026-12-30T19:41:35.046000+07:00"
}
```

AWS đã chấp nhận yêu cầu xóa secret, với thời điểm dự kiến xóa vĩnh viễn là 30/12/2026 lúc 19:41:35 (UTC+7). Secret đang trong thời gian chờ khôi phục, không phải đã bị xóa vĩnh viễn ngay lập tức.

**Kết luận CP4:** Có xác nhận cleanup thành công từ script và bằng chứng Secrets Manager đã lên lịch xóa secret. Báo cáo không khẳng định có thêm kiểm tra tài nguyên độc lập ngoài các bằng chứng đã lưu.

## Phần tự chọn hoặc lỗi còn gặp

### L4 – Release và rollback (`v1 → v2 → v1`)

Đã thực hiện cả triển khai phiên bản mới và quay lui về phiên bản ban đầu.

**1. Triển khai v2**

```bash
./aws/lab.sh deploy v2
./aws/lab.sh verify
```

Trích kết quả deploy (`09-deploy-v2.txt`):

```text
Successfully created/updated stack - day16-2a202603997-cli
Deployed v2 (sha256:3e86d45257d96a0eda7313b51b16e23b87f354f471d2627c031d3f68fc16023a). Run aws/lab.sh endpoint to get the task URL.
```

Kết quả verify (`10-verify-v2.txt`):

```text
DAY16_SMOKE {"status": "ok", "version": "v2", "model": "gpt-4.1-mini", "provider": "openai", "request_id": "08fa262c80e343f2b97af7f41b0992bf", "reply": "Theo ghi chú Day 16, triển khai chatbot trên cloud gồm các bước chính: Đầu tiên, lưu trữ image của chatbot trên ECR (Elastic Container Registry). Sau đó, dùng ECS (Elastic Container Service) để lên lịch và quản lý service chatbot. Fargate cung cấp tài nguyên compute để chạy container, và CloudWatch nhận và quản lý các log của ứng dụng."}
```

Log tương ứng (`13-rollback-logs.txt`):

```text
2026-11-30T12:31:29.640000+00:00 ecs/chatbot/9dd3b4ee0e6d4d21a311ce729c7c260c INFO:     chat_ok request_id=08fa262c80e343f2b97af7f41b0992bf version=v2 latency_ms=2702 tool_calls=1
```

**2. Rollback về v1**

```bash
./aws/lab.sh deploy v1
./aws/lab.sh verify
```

Kết quả deploy (`11-rollback-v1.txt`):

```text
Waiting for changeset to be created..
Waiting for stack create/update to complete
Successfully created/updated stack - day16-2a202603997-cli
Deployed v1 (sha256:3e86d45257d96a0eda7313b51b16e23b87f354f471d2627c031d3f68fc16023a). Run aws/lab.sh endpoint to get the task URL.
```

Kết quả verify (`12-verify-rollback.txt`):

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gpt-4.1-mini", "provider": "openai", "request_id": "172111d8f1344e0aa336951543ba61b6", "reply": "Theo ghi chú Day 16, triển khai chatbot trên cloud gồm các bước chính: Đưa ảnh (image) lên ECR để lưu trữ, dùng ECS để lên lịch cho dịch vụ, Fargate cung cấp tài nguyên tính toán, và CloudWatch nhận nhật ký để giám sát."}
```

Log tương ứng (`13-rollback-logs.txt`):

```text
2026-11-30T12:34:53.942000+00:00 ecs/chatbot/9a91c5cfba4a423ea05369971825ed31 INFO:     chat_ok request_id=172111d8f1344e0aa336951543ba61b6 version=v1 latency_ms=2630 tool_calls=1
```

**3. Tổng hợp kết quả**

| Giai đoạn | Release | Status | Request ID | Latency (ms) | Tool calls |
| --- | --- | --- | --- | ---: | ---: |
| Deploy ban đầu | `v1` | `ok` | `00933534af264be0876911bf16d07e24` | 3834 | 1 |
| Deploy mới | `v2` | `ok` | `08fa262c80e343f2b97af7f41b0992bf` | 2702 | 1 |
| Rollback | `v1` | `ok` | `172111d8f1344e0aa336951543ba61b6` | 2630 | 1 |

Cả ba lần verify đều thành công và có log khớp request ID. Log còn ghi nhận các task mới khởi động với `agent_ready version=v2` rồi `agent_ready version=v1`, cho thấy ECS thực hiện thay thế task khi cập nhật release.

**Nhận xét:** Hai tag `v1` và `v2` có cùng image digest trong lượt chạy này. Bài thử chứng minh việc thay đổi cấu hình release, triển khai lại task và quay về release ban đầu; không chứng minh rollback giữa hai image có nội dung mã nguồn khác nhau. Provider và model giữ nguyên trong cả ba giai đoạn.

### Lỗi gặp phải và kết quả xử lý

| Lỗi | Nguyên nhân / kết quả |
| --- | --- |
| `./aws/lab.sh: No such file or directory` | Chạy lệnh từ thư mục lưu evidence thay vì thư mục gốc repo. Đã quay lại thư mục gốc để chạy đúng script. |
| `AccessDeniedException` khi gọi `ssm:DescribeParameters` | IAM User thiếu quyền liệt kê metadata của SSM Parameter Store trong lần cleanup đầu. Lần chạy lại đã trả về `cleanup_ok lab=day16-2a202603997-cli`. Log không ghi lại thao tác thay đổi quyền cụ thể. |

Trích thông báo lỗi IAM ban đầu (đã lược bỏ ARN tài khoản):

```text
AccessDeniedException: ... is not authorized to perform: ssm:DescribeParameters
... because no identity-based policy allows the ssm:DescribeParameters action
```

Sau lần chạy lại, yêu cầu xóa secret cũng thành công. Không còn lỗi chặn được ghi nhận trong kết quả cuối cùng.

### Kết luận

Hoàn thành các checkpoint deploy, verify, đối chiếu log, giải thích kiến trúc và cleanup theo hướng AWS CLI. Phần tự chọn L4 cũng đã thực hiện đầy đủ chuỗi `v1 → v2 → v1` với các phản hồi và log thực tế. Không sử dụng dữ liệu mẫu để thay thế bằng chứng của lượt chạy.

