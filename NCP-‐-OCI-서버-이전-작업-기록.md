# NCP -> OCI 서버 이전 작업 기록

## 1. 목적
우리 서비스 인프라를 NCP에서 OCI 프리티어 기반으로 이전했다.  
무엇을 변경했고 왜 그렇게 했는지를 PR/위키 용으로 정리한 글이다.

## 2. 변경 배경
- 비용 최적화 및 서버 이전 필요
- 기존 구성(NCP 서버/DB/Object Storage 분리) 대비 OCI 프리티어 제약 고려 필요
- 운영 환경 재현 가능성과 자동 배포 추적성(SHA 태그) 확보 필요

## 3. 변경 범위
- 서버: OCI VM 생성 및 런타임 이전
- DB: PostgreSQL 데이터 이전 및 마이그레이션 재정렬
- 스토리지: NCP Object Storage -> OCI Object Storage 이관
- 배포: 이미지 저장소를 OCIR로 변경, 수동 배포 경로 정리
- 네트워크: 인바운드/방화벽/도메인/TLS 설정 정비

## 4. 아키텍처 변경 (Before / After)

- 배포 레지스트리를 NCP Container Registry에서 OCIR로 전환했다.

### Before (NCP)
```mermaid
flowchart LR
  U[User] --> DNS[Domain]
  DNS --> NCPHOST[NCP Host Nginx Docker Compose]
  NCPHOST --> NCPDB[NCP DB]
  NCPHOST --> NCPOS[NCP Object Storage]

  CI[Local CI] -. image push .-> NCPREG[NCP Container Registry]
  NCPHOST -. image pull .-> NCPREG

```

### After (OCI)
```mermaid
flowchart LR
  U[User] --> DNS[Domain]
  DNS --> OCIHOST[OCI VM Nginx Docker Compose]
  OCIHOST --> PG[PostgreSQL on OCI VM]
  OCIHOST --> OCIOS[OCI Object Storage]

  CI[Local CI] -. image push .-> OCIR[OCI Container Registry OCIR]
  OCIHOST -. image pull .-> OCIR

```

## 주요 작업 내용
1. OCI VM/네트워크 구성
    * 컴퓨트 인스턴스 및 VNIC/서브넷 구성
    * 인바운드 규칙(80/443) 및 서버 방화벽 정리
2. DB 이전
    * VM 내 PostgreSQL 설치
    * 앱 사용자/DB 권한 재구성
    * 기존 데이터 복원 후 애플리케이션 마이그레이션 재실행
3. Object Storage 이전
    * rclone 기반 1차 전체 복사 + cutover 직전 delta sync
    * 최종 동기화 후 애플리케이션 저장소 엔드포인트 전환
4. 배포 경로 변경
    * 컨테이너 레지스트리를 OCIR로 전환
    * SHA 태그 기준 이미지 pull/deploy 체계 확립
    * 운영 반영 시 마이그레이션 -> 서비스 기동 순서로 고정
5. Nginx TLS 정비
    - 리버스 프록시 사이트 설정 재배치
    - certbot 인증 적용 및 갱신 검증
    - Nginx 설정 변경 시 자동 배포에서 롤백 가능하도록 배포 전 백업 단계 추가
        - `/etc/nginx/sites-available`, `nginx.conf`를 타임스탬프 디렉터리로 백업

## 6. 이전 중 이슈 및 대응
* ARM 인스턴스 우선 검토: 성능 이점 때문에 ARM을 먼저 시도했으나, 해당 리전에서 ARM 가용 용량 부족으로 생성 실패 -> AMD 인스턴스로 전환
* 인증서 발급 경로 이슈: `certonly --webroot` 경로로 우회
* 레지스트리 인증 토큰 1회성 노출: 발급/보관 절차 문서화

## 7. 검증 결과
* 서비스 기동/헬스체크 정상
* DB 마이그레이션 및 주요 기능 동작 확인
* Object Storage 접근/파일 업로드 경로 정상
* Nginx/TLS 및 외부 접근(도메인) 정상

## 8. 영향도
- 인프라 런타임 및 배포 경로 변경
- 애플리케이션 비즈니스 로직 변경 없음
- 운영/배포 문서 최신화 필요

## 9. 롤백 전략
- 이전 기간 동안 NCP 리소스 유지
- 데이터 정합성 이슈 발생 시 마지막 백업 시점 기준 복구
- Nginx 설정 오류 시 배포 직전 백업본으로 즉시 복구

## 10. 참고 PR/커밋
- [guide](https://ienfi.github.io/infra/cloud/oracle-freetier/)
- [#262](https://github.com/boostcampwm2025/web25-ittda/pull/262)