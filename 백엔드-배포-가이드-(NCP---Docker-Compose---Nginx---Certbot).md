> 참고: 이전에 직접 작성한 배포 문서도 참고하여 진행함
> 
> 
> https://github.com/boostcampwm2025/web25-web-os-emulation/wiki/%EB%B0%B0%ED%8F%AC
> 

---

## 0) 사전 준비

- 배포 서버: NCP 클라우드 서버(공인 IP 보유)
- DB: NCP Cloud DB for PostgreSQL
- Object Storage: NCP Object Storage
- 컨테이너 레지스트리: NCP Container Registry (NCR)
- 로컬 환경: Docker build/push 가능 환경 (Mac 등 가능)
- 배포 서버 접속 포트 `[포트]` 는 **내 IP만 허용**(ACG).
    - 장소 이동 시 ACG 규칙(허용 IP) 수정 필요
    - 팀원이 접속하려면 각자 IP를 ACG에 추가해야 함

---

## 1) SSH 키 생성 및 서버 접속

### 1-1. SSH 키 생성 (로컬)

```bash
ssh-keygen -t ed25519 -f ~/.ssh/ittda -C"ittda"

```

### 1-2. root로 최초 접속 (초기 설정용)
> 첫 접속은 `.pem` 파일 통해 관리자 비밀번호를 얻어야 함

```bash
ssh -i ~/.ssh/ittda root@[공인 아이피] -p [포트]

```

---

## 2) SSHD 설정

### 2-1. `/etc/ssh/sshd_config` 편집

> 위의 이전 문서대로 기본 설정 후, 아래 항목을 추가로 반영
> 

```
PubkeyAuthentication yes
PasswordAuthentication no
PermitRootLogin prohibit-password
AuthorizedKeysFile .ssh/authorized_keys
AllowUsers deploy
UsePAM yes

```

- `PasswordAuthentication no`: 비밀번호 로그인 차단
- `PermitRootLogin prohibit-password`: root 로그인은 **비밀번호 금지**, 키 인증만 허용
    - root 로그인을 아예 막지는 않았음 (완전 차단은 부담이라 키 인증만 허용해둠)
- `AllowUsers deploy`: deploy 유저만 SSH 허용

---

## 3) deploy 유저 생성 및 운영 접속 방식

- `deploy` 유저를 추가하고 비밀번호도 설정
- `deploy` 에 sudo 권한 부여(운영 작업은 deploy로 진행)

> 이후 접속은 root가 아니라 deploy로
> 

```bash
ssh -p [포트] -i ~/.ssh/ittda deploy@[공인 아이피]

```

---

## 4) 서버 기본 준비: 코드 클론 / Docker 설치

- 배포 서버에서
    - git clone
    - docker 설치
    - docker compose 사용 가능하도록 구성

> (여기 단계는 환경마다 상이하니 기존 위키 배포 문서의 설치 절차를 따르는 전제로 둠)
> (기존 위키는 rocky, 이번엔 ubuntu)

---

## 5) PostgreSQL Cloud DB 생성 (NCP)

### 5-1. DB 접근 허용 (ACG)

- DB 접근 제어(ACG) 설정 필요
- **DB 인바운드**: 배포 서버 **private IP** 허용
- **서버 아웃바운드**: DB **private IP** 로 5432 허용

> 요약: DB는 인바운드로 서버 private ip를, 서버는 아웃바운드로 db private ip
> 

### 5-2. DB/유저 생성 및 권한 설정

- DB 생성
- 유저 생성
- 권한 부여

### 5-3. 생성 옵션(기록)

- DB 선택
- 서버 세대: G3
- 엔진 버전: (선택한 버전)
- 고가용성: 끄기
- 백엔드 서버 VPC 선택
- 나머지 기본값 유지

입력값 예시:

- userid: `[아이디]`
- 접근제어: `[서버 private Id]`
- 비밀번호: `[랜덤 문자]`
- db 포트: `5432`
- 디비명: `[디비명]`
- 백업: 3일

### 5-4. PostGIS 설치

- DB 서비스 관리 > extension에서 **postgis 설치 필요**

### 5-5. 배포 서버 환경변수 설정 (DATABASE_URL)

배포 서버 `.env`에 설정:

```
DATABASE_URL="postgresql://[아이디]:[비번, 특문은 인코딩]@[디비 private IP]:5432/[디비명]?schema=public"

```

---

## 6) Object Storage 생성 (NCP)

참고 문서:

https://guide.ncloud-docs.com/docs/objectstorage-start

환경변수 예시:

```
S3_ENDPOINT="kr.object.ncloudstorage.com"
S3_REGION="kr-standard"
S3_ACCESS_KEY=[ncp access key]
S3_SECRET_KEY=[ncp secret key]
S3_BUCKET=[object bucket name]
S3_FORCE_PATH_STYLE="true"

```

---

## 7) Container Registry (NCR) 준비

레지스트리 주소 예시:

- 레지스트리:
    
    `[레지스트리 이름].kr-standard.ncr.ntruss.com`
    
- 퍼블릭 엔드포인트(로그인에 사용):
    
    `[레지스트리 이름].kr.ncr.ntruss.com`
    

---

## 8) 배포 시작 (마이그레이션 → 이미지 빌드/푸시 → 서버에서 pull/up)

### 8-1. 작업 위치

- 클론 받은 프로젝트 폴더 `web-ittda` 내부에서 진행

### 8-2. 배포 서버에서 마이그레이션 실행

```bash
pnpm -C backend db:mig:run:prod

```

### (이슈) docker login이 안 될 때: DNS 문제 해결

상위 DNS로 전달이 안 되어 docker login 실패했을 때 아래를 적용:

```bash
sudo sed -i's/^#DNS=.*/DNS=8.8.8.8 1.1.1.1/' /etc/systemd/resolved.conf
sudo sed -i's/^#FallbackDNS=.*/FallbackDNS=9.9.9.9/' /etc/systemd/resolved.conf
sudo systemctl restart systemd-resolved

sudo resolvectl dns eth0 8.8.8.8 1.1.1.1
sudo resolvectl domain eth0 ~.

```

### 8-3. 로컬에서 이미지 빌드 & 푸시

> “로컬에서 빌드하고 푸시하면 됨”
> 
1. 로그인

```bash
docker login [레지스트리 이름].kr.ncr.ntruss.com

```

- 유저네임: **액세스토큰**
- 비밀번호: **시크릿 토큰**
1. (리눅스가 아닌 환경에서 빌드/푸시 필요 시) buildx 사용

> 아래 명령어 두 개(docker build / docker push) 말고 이걸 사용
> 

```bash
docker buildx build --platform linux/amd64 \
  -t [레지스트리 이름].kr.ncr.ntruss.com/backend:latest \
  -f backend/Dockerfile . \
  --push

```

1. (일반 방식) build → push

```bash
docker build -t [레지스트리 이름].kr.ncr.ntruss.com/backend:latest -f backend/Dockerfile .
docker push [레지스트리 이름].kr.ncr.ntruss.com/backend:latest

```

### 8-4. 배포 서버에서 컨테이너 실행

> 여기서부터 배포 서버에서 수행
> 

```bash
sudo docker compose pull
sudo docker compose up -d

```

- pull에서 에러 나면 docker login도 `sudo`로 다시 진행

### (주의) pull 받을 때마다 용량 부족하면 실행

- 안 쓰는 컨테이너 삭제

```bash
docker container prune -f

```

- 안 쓰는 이미지 삭제

```bash
docker image prune -f

```

- 전체 정리(네트워크/빌드캐시 포함)

```bash
docker system prune -f

```

> 대체로 안전하지만, CI/빌드 캐시가 사라져서 다음 빌드가 느려질 수 있음
> 

### 8-5. 로컬헬스 체크

```bash
curl -i http://127.0.0.1:4000

```

---

## 9) Nginx 설치 및 리버스 프록시 설정

### 9-1. (이슈) Ubuntu 24.04 `ubuntu.sources` 문제 해결

> ubuntu.sources가 deb822 형식이라 막힌다?
> 
> 
> Ubuntu 24.04부터 sources.list 대신 `.sources`를 기본으로 사용
> 
> URIs가 repo.ncloud.com으로 되어 있어 막힘 → archive.ubuntu.com으로 교체
> 

```bash
sudo sed -i's|http://repo.ncloud.com/ubuntu/|http://archive.ubuntu.com/ubuntu/|g' /etc/apt/sources.list.d/ubuntu.sources

```

### 9-2. Nginx 설치

```bash
sudo apt update
sudo apt install -y nginx

```

### 9-3. (이슈) IPv6 소켓 바인딩 실패 대응

> 서버에서 IPv6가 비활성이라 Nginx 실패 → listen [::] 라인 주석 처리
> 

```bash
sudo sed -i's/^\s*listen \[::\]:80 default_server;/# listen [::]:80 default_server;/' /etc/nginx/sites-available/default

```

### 9-4. Nginx 시작

```bash
sudo nginx -t
sudo systemctl start nginx

```

### 9-5. (이슈) 상태 복구

```bash
sudo dpkg --configure -a

```

### 9-6. 서버 블록 설정 파일 생성

```bash
sudotee /etc/nginx/sites-available/ittda-be <<'EOF'
server {
    listen 80;
    server_name ittda-be.o-r.kr;

    location / {
        proxy_pass http://127.0.0.1:4000;
        proxy_http_version 1.1;
        proxy_set_header Host$host;
        proxy_set_header X-Real-IP$remote_addr;
        proxy_set_header X-Forwarded-For$proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto$scheme;
    }
}
EOF

```

### 9-7. enabled 연결 및 재시작

```bash
sudoln -s /etc/nginx/sites-available/ittda-be /etc/nginx/sites-enabled/ittda-be
sudo nginx -t
sudo systemctl restart nginx

```

---

## 10) HTTPS 발급 (Certbot)

### 10-1. 설치 및 발급

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d ittda-be.o-r.kr

```

발급 과정 입력:

- 이메일 입력
- Y
- N

### 10-2. 확인

```bash
curl -I http://ittda-be.o-r.kr
curl -I https://ittda-be.o-r.kr

```

### 10-3. 갱신 테스트

```bash
sudo certbot renew --dry-run

```

---

## 11) 백엔드 로그 확인

### 11-1. 백그라운드 로그 파일로 저장

```bash
nohup docker compose logs -f backend >> ~/backend.log 2>&1 &

```

### 11-2. 실시간 보기

```bash
docker compose logs -f backend

```

---

## 12) DB 접속/확인 방법

```bash
psql "postgresql://[아이디]:[비번, 특문은 인코딩]@[디비 private IP]:5432/[디비명]"

```

테이블 목록:

```sql
\dt

```

---

## 13) (중요) WebSocket 설정 누락 가능: Nginx에 `/socket.io` 추가

배포 서버에서 설정 편집:

```bash
vim /etc/nginx/sites-available/ittda-be

```

> location / 위에 아래 블록을 추가
> 

```
location /socket.io {
proxy_pass http://127.0.0.1:4000;
proxy_http_version1.1;
proxy_set_header Upgrade$http_upgrade;
proxy_set_header Connection"upgrade";
proxy_set_header Host$host;
proxy_set_header X-Real-IP$remote_addr;
proxy_set_header X-Forwarded-For$proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto$scheme;
}

```

적용:

```bash
sudo nginx -t
sudo systemctl reload nginx

```

---

## 14) NCP Object Storage CORS 설정

참고:

- https://guide.ncloud-docs.com/docs/objectstorage-troubleshoot-common#CORS%EC%98%A4%EB%A5%98
- https://api.ncloud-docs.com/docs/storage-objectstorage-putbucketcors

### 14-1. awscli 설치 (로컬)

```bash
brew install awscli

```

### 14-2. AWS 환경변수 설정

(임시)

```bash
export AWS_ACCESS_KEY_ID="[발급받은_키]"
export AWS_SECRET_ACCESS_KEY="[발급받은_시크릿]"
export AWS_DEFAULT_REGION="kr-standard"

```

(영구)

```bash
printf'\nexport AWS_ACCESS_KEY_ID="발급받은_키"\nexport AWS_SECRET_ACCESS_KEY="발급받은_시크릿"\nexport AWS_DEFAULT_REGION="kr-standard"\n' >> ~/.zshrc
source ~/.zshrc

```

> 실제로는 임시로 했었고, 영구 설정 방법도 같이 기록해둠
> 

### 14-3. 현재 CORS 정책 확인

```bash
aws --endpoint-url=https://kr.object.ncloudstorage.com s3api get-bucket-cors --bucket [버킷 이름]

```

### 14-4. `cors.xml` 작성

> Origin은 프론트 주소로 설정
> 

```xml
<CORSConfiguration>
<CORSRule>
<AllowedOrigin>https://web25-ittda-frontend.vercel.app</AllowedOrigin>
<AllowedMethod>GET</AllowedMethod>
<AllowedMethod>PUT</AllowedMethod>
<AllowedMethod>HEAD</AllowedMethod>
<AllowedHeader>*</AllowedHeader>
<ExposeHeader>ETag</ExposeHeader>
<MaxAgeSeconds>300</MaxAgeSeconds>
</CORSRule>
</CORSConfiguration>

```

### 14-5. `put-bucket-cors.js` 스크립트 작성

`scripts/put-bucket-cors.js`:

```jsx
#!/usr/bin/env node
const fs = require('fs');
const https = require('https');
const crypto = require('crypto');

function usage() {
  console.error(
    'Usage: node scripts/put-bucket-cors.js <bucket> <cors-xml-path> [region] [endpoint]',
  );
  console.error('Example: node scripts/put-bucket-cors.js ittda-prod-assets cors.xml');
  process.exit(1);
}

const bucket = process.argv[2];
const xmlPath = process.argv[3];
const region = process.argv[4] || 'kr-standard';
const endpoint = process.argv[5] || 'https://kr.object.ncloudstorage.com';

if (!bucket || !xmlPath) usage();

const accessKeyId = process.env.AWS_ACCESS_KEY_ID;
const secretAccessKey = process.env.AWS_SECRET_ACCESS_KEY;
if (!accessKeyId || !secretAccessKey) {
  console.error('Missing AWS_ACCESS_KEY_ID or AWS_SECRET_ACCESS_KEY');
  process.exit(1);
}

const body = fs.readFileSync(xmlPath);
const host = endpoint.replace(/^https?:\/\//, '');
const amzDate = new Date().toISOString().replace(/[:-]|\.\d{3}/g, '');
const dateStamp = amzDate.slice(0, 8);
const payloadHash = crypto.createHash('sha256').update(body).digest('hex');
const contentMd5 = crypto.createHash('md5').update(body).digest('base64');

const canonicalUri = `/${bucket}`;
const canonicalQueryString = 'cors=';
const canonicalHeaders =
  `content-md5:${contentMd5}\n` +
  'content-type:application/xml\n' +
  `host:${host}\n` +
  `x-amz-content-sha256:${payloadHash}\n` +
  `x-amz-date:${amzDate}\n`;
const signedHeaders =
  'content-md5;content-type;host;x-amz-content-sha256;x-amz-date';
const canonicalRequest = [
  'PUT',
  canonicalUri,
  canonicalQueryString,
  canonicalHeaders,
  signedHeaders,
  payloadHash,
].join('\n');

const stringToSign = [
  'AWS4-HMAC-SHA256',
  amzDate,
  `${dateStamp}/${region}/s3/aws4_request`,
  crypto.createHash('sha256').update(canonicalRequest).digest('hex'),
].join('\n');

function hmac(key, data) {
  return crypto.createHmac('sha256', key).update(data, 'utf8').digest();
}

const kDate = hmac(`AWS4${secretAccessKey}`, dateStamp);
const kRegion = hmac(kDate, region);
const kService = hmac(kRegion, 's3');
const kSigning = hmac(kService, 'aws4_request');
const signature = crypto
  .createHmac('sha256', kSigning)
  .update(stringToSign, 'utf8')
  .digest('hex');

const authorization =
  `AWS4-HMAC-SHA256 Credential=${accessKeyId}/${dateStamp}/${region}/s3/aws4_request, ` +
  `SignedHeaders=${signedHeaders}, Signature=${signature}`;

const options = {
  method: 'PUT',
  host,
  path: `/${bucket}?cors`,
  headers: {
    Host: host,
    'Content-Type': 'application/xml',
    'Content-MD5': contentMd5,
    'Content-Length': String(body.length),
    'x-amz-content-sha256': payloadHash,
    'x-amz-date': amzDate,
    Authorization: authorization,
  },
};

const req = https.request(options, (res) => {
  const chunks = [];
  res.on('data', (d) => chunks.push(d));
  res.on('end', () => {
    const text = Buffer.concat(chunks).toString('utf8');
    console.log(`status=${res.statusCode}`);
    if (text) console.log(text);
  });
});
req.on('error', (err) => {
  console.error(err);
  process.exit(1);
});
req.write(body);
req.end();


```

### 14-6. CORS 정책 적용

```bash
node scripts/put-bucket-cors.js ittda-prod-assets cors.xml

```

---

## (부록) 배포 중 자주 보는 파일/명령

- Nginx 설정:
    - `/etc/nginx/sites-available/ittda-be`
    - `/etc/nginx/sites-enabled/ittda-be`
- 배포 서버 내부 로컬 테스트:
    - `curl -i http://127.0.0.1:4000`