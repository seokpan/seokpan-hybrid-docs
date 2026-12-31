# SeokPan Hybrid Cloud Documentation

이 저장소는 **석판팀 「石나가는 판단」 2차 프로젝트의 공용 문서 저장소**입니다.

[1차 프로젝트](https://github.com/seokpan/seokpan-docs)에서는 팀별 투표로 한 수를 정하는 실시간 오목 서비스를 온프레미스 Kubernetes에 구축했습니다. 2차에서는 같은 서비스를 **Red Hat OpenShift Service on AWS(ROSA)**에 배포하고 온프레미스와 AWS를 연결했습니다.

새 테스트 DB를 사용해 ROSA에서 게임 상태 조회와 투표를 확인했습니다. 온프레미스 백업 서버에서 WireGuard VPN을 거쳐 Amazon RDS에 접속했고, 별도 격리 환경에서 복구 절차 일부를 시험했습니다. [기존 데이터 이관과 운영 서비스 전환은 시험 범위에서 제외했습니다.](execution/B_FINAL_SCOPE_DISPOSITION_20261021.md)

[서비스 배포와 동작 확인](execution/B_RUNTIME_AND_PROJECT_CLOSEOUT_20261020.md) · [AWS 인프라와 VPN 연결](execution/FOUNDATION_HYBRID_EXECUTION_RESULTS_20261022.md) · [부하 시험 결과](execution/HPA_ATTEMPT04_VERIFIED_RESULTS_20261021.md)

## Architecture

평상시에는 사용자 요청을 AWS에서 처리하고, 온프레미스는 이미지 빌드와 백업을 담당하도록 설계했습니다. 아래 그림은 설계와 단계별 시험 결과를 종합한 구성도입니다. 시험을 마친 뒤 ROSA 클러스터를 삭제했습니다.

![석판 2차 프로젝트의 ROSA 서비스, 백업 서버 연결, CI/CD, 모니터링, Terraform 관리 범위](architecture/seokpan-hybrid-overview.svg)

[구성도 확대](architecture/seokpan-hybrid-overview.svg) · [목표 아키텍처](architecture/diagrams/01-logical-architecture.svg) · [물리 배치도](architecture/diagrams/02-physical-architecture.svg) · [상세 설계도 12장](architecture/README.md)

- **서비스와 데이터** — OpenShift Route가 화면 요청과 API·WebSocket 요청을 구분합니다. 회원 정보와 대국 결과는 RDS for MariaDB에, 세션과 진행 중인 게임 상태는 ElastiCache for Valkey에 저장합니다.
- **빌드와 배포** — 온프레미스 Jenkins가 이미지를 빌드하고 배포 설정 변경을 PR로 제안합니다. 클라우드용 설정은 Argo CD가 ROSA에 반영하고, 노드는 ECR에서 이미지를 가져오도록 구성했습니다. 복구용 설정은 별도로 관리했습니다.
- **모니터링** — OpenShift의 사용자 워크로드 모니터링(UWM)에서 백엔드 3개의 지표 수집 상태를 확인했습니다. 부하 시험에서는 복제본 수와 DB 연결 수도 별도로 기록했습니다.
- **인프라 관리** — Terraform 상태를 `bootstrap`, `foundation`, `rosa`로 분리했습니다. 시험용 클러스터를 삭제할 때 네트워크와 데이터베이스를 유지할 수 있도록 관리 범위를 나눴습니다.

<details>
<summary>영역별 상세 설계도 보기</summary>

- [사용자 요청과 TLS](architecture/diagrams/04-service-traffic-tls.svg) · [하이브리드 네트워크와 VPN](architecture/diagrams/03-hybrid-network.svg)
- [CI/CD와 릴리스 전달](architecture/diagrams/06-cicd-release-flow.svg) · [Terraform과 GitOps의 관리 범위](architecture/diagrams/07-iac-gitops-ownership.svg)
- [모니터링과 시험 기록](architecture/diagrams/09-observability-evidence.svg) · [백업과 오프라인 복구](architecture/diagrams/10-backup-offline-recovery.svg)
- [1차에서 2차로 변경된 구성](architecture/diagrams/12-migration-responsibility.svg)

</details>

## Implementation & Validation

### 구축 및 검증 결과

| 영역 | 확인한 내용 | 근거 |
| --- | --- | --- |
| Terraform | 공통 인프라의 RDS 설정 차이를 해소하고 다시 실행한 `terraform plan`에서 변경 사항 0건을 확인했습니다. | [상태 분리](https://github.com/seokpan/seokpan-hybrid-infra#terraform-state) · [검증 기록](execution/FOUNDATION_HYBRID_EXECUTION_RESULTS_20261022.md) |
| ROSA 클러스터 | 최초 설치 후 노드 9대(Control Plane 3대, Infra 3대, Compute 3대)가 모두 `Ready` 상태였습니다. | [설치 기록](execution/TJUNG03_COMPLETED_RESULTS_20261016.md) |
| 데이터 연결 | RDS와 Valkey의 TLS 연결을 확인했습니다. 잘못된 CA 인증서와 호스트명으로 각각 TLS 연결을 시도한 4건과 잘못된 Valkey 인증 정보를 사용한 1건이 모두 거부됐습니다. | [시험 결과](execution/TJUNG03_COMPLETED_RESULTS_20261016.md) · [검사 도구 PR](https://github.com/seokpan/seokpan-hybrid-infra/pull/71) |
| CI/CD | Jenkins에서 프론트엔드와 백엔드 이미지를 빌드하고 검사했습니다. Harbor와 ECR의 최종 이미지 다이제스트가 일치했고, 복구용과 클라우드용 GitOps PR이 각각 병합됐습니다. | [빌드 및 스캔](evidence/T21/jenkins-build-scan-smoke-20261014-01/summary.md) · [PR 생성 기록](evidence/T21/jenkins-promotion-write-20261014-01/summary.md) · [복구용 PR](https://github.com/seokpan/seokpan-hybrid-gitops/pull/48) · [클라우드용 PR](https://github.com/seokpan/seokpan-hybrid-gitops/pull/49) |
| 애플리케이션 배포 | 프론트엔드와 백엔드 Pod를 각각 3개씩 실행하고 Argo CD에서 `Synced`와 `Healthy`를 확인했습니다. 클라이언트 6개를 방 2개에 나눠 180초간 시험한 결과, 상태 조회 169건과 투표 24건이 모두 성공했습니다. | [배포 및 게임 시험](execution/B_RUNTIME_AND_PROJECT_CLOSEOUT_20261020.md) |
| 모니터링 | 가용성, 컨테이너 재시작, HTTP 5xx 비율에 대한 규칙 3개를 로드했습니다. 이후 앱 기동 시 백엔드 3개 모두 `up=1`을 확인했습니다. 실제 장애 발생 시 알림 전달 여부는 확인하지 못했습니다. | [수집 설정](https://github.com/seokpan/seokpan-hybrid-gitops/blob/main/platform/rosa-monitoring/app/servicemonitor-backend.yaml) · [규칙 적용](evidence/T15/monitoring-gitops-sync-20261016-01/summary.md) · [기동 기록](execution/B_RUNTIME_AND_PROJECT_CLOSEOUT_20261020.md) |
| 하이브리드 연결 | 온프레미스 백업 서버가 VPN을 거쳐 RDS에 접속했을 때 TLS 암호화와 원본 출발지 IP 보존을 확인했습니다. | [VPN 연결 시험](execution/FOUNDATION_HYBRID_EXECUTION_RESULTS_20261022.md) |
| 복구 예행 | 격리된 환경에서 테스트 데이터를 복원하고 백엔드 API를 통해 로그인, 랭킹 조회, 새 게임 결과 저장을 확인했습니다. | [부분 복구 시험](evidence/T18/business-fixture-20261005-01/summary.md) |

### 부하 시험과 검증 범위

백엔드에 수평 자동 확장(HPA)을 설정한 뒤 가상 사용자 수를 단계적으로 늘려 **게스트의 로비와 랭킹 조회**를 시험했습니다.

| 가상 사용자 | 관측 시간 | 요청 결과 | 응답 시간 p95 |
| ---: | ---: | --- | ---: |
| 10명 | 약 181초 | 1,810건 모두 성공 | 25.9ms |
| 50명 | 약 301초 | 15,044건 모두 성공 | 54.5ms |
| 100명 | 약 301초 | 30,084건 모두 성공 | 90.0ms |
| 200명 | 약 2.2초 | 로비 조회 200건 중 16건 응답 미확인 후 중단 | — |

100명 구간까지 모든 요청에서 HTTP 200과 정상 응답 내용을 확인했습니다. 200명 구간은 초반에 응답을 확인하지 못한 요청이 발생해 시험 중단 기준을 넘었습니다. HTTP 5xx 응답은 없었습니다. 이 구간에는 복제본과 DB 연결 수를 기록한 표본이 없고 요청 기록에도 상세 예외가 남아 있지 않아 원인을 확정하지 못했습니다.

부하 시험 구간에 수집한 70개 표본에서 백엔드 복제본은 최대 6개, DB 연결은 최대 23개였습니다. 자동 확장과 축소의 전체 과정, 실시간 게임의 최대 동시 접속자 수는 이 시험으로 확인하지 못했습니다. [단계별 측정값과 중단 기준](execution/HPA_ATTEMPT04_VERIFIED_RESULTS_20261021.md)

### 복구 목표와 시험 종료

- **재해 복구** 목표는 10분 이내 서비스 복구(RTO)와 DB 데이터 손실 구간 30분 이내(RPO)입니다. 15분 주기 백업을 계획했으며, 실제 운영 주기와 전체 복구 목표 달성 여부는 검증하지 못했습니다. [복구 설계 결정](design/03_DETAILED_DESIGN.md#recovery-design-decision-20261005)
- **롤링 배포 시험**은 부하 발생기 준비 단계에서 중단돼 배포 중 서비스 연속성을 확인하지 못했습니다. [시험 기록](execution/B_RUNTIME_AND_PROJECT_CLOSEOUT_20261020.md)
- **시험 환경 정리** 과정에서 ROSA 클러스터와 모니터링 스냅샷 4개의 삭제를 확인했습니다. AWS 공통 인프라의 정리 범위와 잔존 자원 조회 결과는 별도로 기록했습니다. [ROSA 종료 기록](execution/B_ROSA_FINAL_CLOSEOUT_20261021.md) · [공통 인프라 종료 기록](execution/FOUNDATION_HYBRID_EXECUTION_RESULTS_20261022.md)

## Troubleshooting

### Terraform 실행 오류 후 기존 ROSA 클러스터 유지

클러스터 생성이 끝나기를 기다리는 동안 Red Hat 인증 토큰이 만료돼 `terraform apply`가 오류를 반환했습니다. ROSA에서 클러스터가 이미 준비된 것을 확인한 뒤 실제 리소스와 Terraform 상태를 대조했습니다. 기존 클러스터를 유지한 채 상태 기록을 정리하고 애플리케이션 배포를 이어갔습니다.

[실행 기록](execution/B_RUNTIME_AND_PROJECT_CLOSEOUT_20261020.md) · [ROSA 클러스터 정의](https://github.com/seokpan/seokpan-hybrid-infra/blob/main/terraform/rosa/cluster.tf)

### RDS 설정값이 같은데도 Terraform이 변경을 감지한 원인

암호화 연결을 요구하는 `require_secure_transport` 값은 양쪽 모두 `1`이었지만, 적용 시점이 AWS에서는 `pending-reboot`, Terraform 코드에서는 `immediate`로 달랐습니다. 코드의 적용 방식을 일치시킨 뒤 공통 인프라 전체에 대해 다시 계획을 생성했습니다. DB 재시작이나 추가 적용 없이 변경 사항이 0건임을 확인했습니다.

[원인과 재검사 결과](execution/FOUNDATION_HYBRID_EXECUTION_RESULTS_20261022.md) · [설정 변경 PR](https://github.com/seokpan/seokpan-hybrid-infra/pull/63)

### 부하 시험 재개 전 관측값 검증 자동화

관측이 중단되면 마지막으로 저장된 값만으로는 현재 상태를 판단하기 어렵습니다. Python으로 표본에 기록된 설정 해시와 시험 대상을 현재 설정과 대조하고, 수집한 지 45초 이내인 표본만 다음 검사에 사용하도록 했습니다. 40초 동안 유효한 표본을 확보하지 못하면 재개 절차를 중단하도록 했습니다.

[Python 검증 코드](https://github.com/seokpan/seokpan-hybrid-infra/blob/main/tools/cloud-prestart/repair_stale_hpa_readers.py#L270-L285) · [관측 복구와 시험 재개 기록](https://github.com/seokpan/seokpan-hybrid-infra/pull/109)

## Related Repositories

| 저장소 | 역할 |
| --- | --- |
| [seokpan-hybrid-infra](https://github.com/seokpan/seokpan-hybrid-infra) | Terraform을 이용한 AWS 인프라와 ROSA 구축, VPN 구성, 시험 자동화 |
| [seokpan-hybrid-gitops](https://github.com/seokpan/seokpan-hybrid-gitops) | OpenShift GitOps 배포 설정, 환경별 애플리케이션 구성과 모니터링 설정 |
| [seokpan-hybrid-app](https://github.com/seokpan/seokpan-hybrid-app) | 실시간 투표형 오목 서비스의 프론트엔드와 백엔드, 테스트 및 이미지 빌드 |

## Planning & Design

[기획·설계 문서](design/README.md) 00~04에는 1차에서 이어받은 구성과 2차의 설계 결정을, 05에는 실제 구현과 검증 과정을 기록했습니다.

| 순서 | 문서 | 주요 내용 |
| --- | --- | --- |
| 00 | [프로젝트 출발점](design/00_PROJECT_STARTING_POINT.md) | 1차 종료 시점의 구성과 인계 범위 |
| 01 | [프로젝트 계획](design/01_PROJECT_CHARTER.md) | 목표, 일정, 예산과 성공 기준 |
| 02 | [목표 아키텍처](design/02_TARGET_ARCHITECTURE.md) | AWS와 온프레미스의 역할 및 기술 선택 근거 |
| 03 | [상세 설계](design/03_DETAILED_DESIGN.md) | 네트워크, 데이터, 권한, 배포, 백업과 시험 조건 |
| 04 | [구현 준비](design/04_IMPLEMENTATION_READINESS.md) | 담당자별 준비 사항과 실행 전 확인 절차 |
| 05 | [구현·통합·검증 기록](execution/05_IMPLEMENTATION_AND_VALIDATION.md) | 실제 적용 내역, 인계, 시험 결과와 변경 이력 |

## Execution & Collaboration

- [담당자별 역할과 인계](execution/TEAM_WORK_AND_HANDOFF_GUIDE.md#role-navigation) · [실행 안내](execution/README.md) · [공동 진행표](execution/WORK_TRACKER.md) · [인계 양식](execution/HANDOFF_TEMPLATE.md)
- [시험별 검증 자료](evidence/README.md) · [모니터링 규칙 적용 시험](evidence/T15/monitoring-gitops-sync-20261016-01/summary.md)
- [발표 준비 자료](presentation/README.md) · [발표 자료 선별 기준](presentation/PRESENTATION_BASELINE.md)

<details>
<summary>설계 변경 및 담당자별 종료 기록</summary>

설계와 작업 중에 작성한 문서에는 당시의 준비 상태와 예정 작업이 남아 있습니다. 실행 결과와 종료 범위는 각 시험 및 담당자의 후속 기록을 기준으로 확인합니다.

- **설계와 그림** — [그림 제작 계획](architecture/DIAGRAM_PLAN.md) · [검토 이력](architecture/REVIEW_RECORD.md) · [제작 검증](architecture/PRODUCTION_REVIEW.md) · [복구 목표 개정](https://github.com/seokpan/seokpan-hybrid-docs/pull/30)
- **초기 문서 등록** — [설계와 구성도](https://github.com/seokpan/seokpan-hybrid-docs/pull/3) · [실행과 검증](https://github.com/seokpan/seokpan-hybrid-docs/pull/5) · [발표 준비](https://github.com/seokpan/seokpan-hybrid-docs/pull/7) · [발표 준비 이슈](https://github.com/seokpan/seokpan-hybrid-docs/issues/6)
- **ROSA 담당자 기록** — [개인 작업표](https://github.com/seokpan/seokpan-hybrid-docs/issues/21)의 81개 항목 중 41개를 기존 완료 기준에 따라 확인했습니다. 나머지 40개는 미수행 종료 13개, 종료 범위 제외 18개, 다른 담당자 범위 9개로 구분했습니다. 이 집계는 담당자 개인의 작업 기록입니다. [항목별 판정](execution/B_FINAL_SCOPE_DISPOSITION_20261021.md) · [체크 항목 대조](execution/TJUNG03_CHECKBOX_RECONCILIATION_20261021.md)
- **기록 정리 이력** — [체크 항목 정리 전 README](https://github.com/seokpan/seokpan-hybrid-docs/blob/2de414c618a465f0d94860f4b92f4fb7ac777b7a/README.md) · [저장소 대조](execution/TJUNG03_FULL_REPOSITORY_AUDIT_20261021.md) · [종료 기록 대조](execution/B_GITHUB_FINAL_RECORD_AUDIT_20261021.md) · [최종 반영 PR](https://github.com/seokpan/seokpan-hybrid-docs/pull/140)

</details>
