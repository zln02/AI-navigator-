# AI Workflow Lab

**AI 도구를 비교하고, 실습 중 주고받은 질문과 답변을 프로젝트별로 다시 찾는 Java 웹 앱입니다.**

[도구 탐색 화면](AI/user/tools/navigator.jsp) · [실습 화면](AI/user/lab/session.jsp) · [실습 이력 API](WEB-INF/src/servlet/LabSessionServlet.java) · [설치 및 실행](#설치-및-실행)

> **개발 종료** · 2026년 1~3월 · Java 11 / Tomcat 9 / MySQL 8  
> 학습용 프로젝트입니다. 공개 데모는 제공하지 않습니다. 아래 링크에서 화면과 서버가 실습 이력을 주고받는 과정을 확인할 수 있습니다.

## 프로젝트 개요

실습 중 같은 질문을 여러 도구에 입력하면 어느 프로젝트에서 어떤 답을 받았는지 찾기 어렵습니다. 이 앱은 도구를 고르는 화면과 실습 기록을 연결합니다.

| 사용자가 하는 일 | 구현에서 볼 부분 |
|---|---|
| 목적에 맞는 도구 찾기 | 카테고리·국가·난이도 필터와 키워드 검색, 도구 비교 및 순위 조회 |
| 시나리오별 실습 | 프로젝트별 실습 화면과 Playground에서 AI 도우미 사용 |
| 진도 이어가기 | 완료한 단계와 메모를 [진도 저장 코드](AI/user/lab/save-progress.jsp#L21-L31)에서 받아 [사용자별 진도](WEB-INF/src/dao/UserProgressDAO.java#L21-L92)로 저장하고 실습을 다시 열 때 복원 |
| 지난 답변 찾기 | 질문과 답변을 실행 이력에 저장하고 [Playground](AI/user/lab/playground.jsp#L23-L32)에서 로그인한 사용자의 최근 결과를 최대 6건까지 표시 |

### 핵심 기능

진도와 실행 이력은 따로 저장합니다. 진도는 어디까지 했는지, 실행 이력은 어떤 질문에 어떤 답이 왔는지를 남깁니다. 실행 이력의 저장 경로는 다음과 같습니다.

1. [실습 화면](AI/user/lab/session.jsp)은 질문, 답변, 사용 모델과 프로젝트 번호를 서버에 보냅니다.
2. [실습 이력 서블릿](WEB-INF/src/servlet/LabSessionServlet.java)은 로그인한 계정에서 사용자 번호를 가져와 기록에 넣습니다.
3. [데이터 접근 코드](WEB-INF/src/dao/LabSessionDAO.java)는 사용자별로 내역을 조회합니다. 프로젝트를 지정하면 두 번호가 모두 일치하는 기록만 반환합니다.

이 밖에 뉴스·벤치마크, 구독 플랜과 크레딧, 주문 관리, 관리자 화면이 있습니다.

<details>
<summary>개발 기간과 배포 기록의 범위</summary>

개발 기간은 2026년 1월 22일부터 3월 16일까지의 커밋 기록을 기준으로 표시했습니다. [배포 문서](docs/DEPLOYMENT.md)는 당시 서버 구성 예시입니다. 데이터베이스 이름과 접속 설정은 현재 [DBConnect](WEB-INF/src/db/DBConnect.java)와 아래 실행 절차를 기준으로 확인하세요.

</details>

---

## 기술 스택

### Backend
| 기술 | 버전 | 용도 |
|---|---|---|
| Java (JSP/Servlet) | 11 | 웹 애플리케이션 |
| Apache Tomcat | 9.x | 웹 서버 |
| MySQL | 8.0 | 관계형 데이터베이스 |
| HikariCP | 5.1.0 | 커넥션 풀링 |
| Gson | 2.10.1 | JSON 직렬화 |
| BCrypt | 0.10.2 | 비밀번호 해싱 |
| SLF4J | 1.7.x | 로깅 |

### Frontend
| 기술 | 버전 | 용도 |
|---|---|---|
| Bootstrap | 5.3.3 | UI 컴포넌트 |
| Bootstrap Icons | 1.11.3 | 아이콘 |
| GSAP | 3.x | 애니메이션 |
| Axios | — | HTTP 클라이언트 |

### 아키텍처

로그인한 사용자의 실행 이력을 저장하는 API와 화면을 처음 열 때 기록을 읽는 경로입니다.

```mermaid
flowchart TD
    A["브라우저 · 실습 화면"] --> B["Tomcat 9 · 웹 필터"]
    B --> C["LabSessionServlet"]
    C --> D["LabSessionDAO"]
    D --> E[("MySQL 8")]
    C --> F["JSON 응답"]
    F --> A
    G["Playground 첫 화면"] --> D
    H["실습 진도 · 메모"] --> I["save-progress.jsp"] --> J["UserProgressDAO"] --> E
```

- **조회 경로** · [Playground](AI/user/lab/playground.jsp#L23-L32)는 첫 화면을 그릴 때 데이터 접근 코드(DAO)를 직접 호출합니다. 프로젝트를 선택하면 해당 프로젝트의 기록만 [표시합니다](AI/user/lab/playground.jsp#L187-L211).
- **저장 상태의 한계** · [진도 저장](AI/user/lab/session.jsp#L648-L674) 표시가 서버의 저장 성공을 보장하지 않습니다. [실행 이력 저장](AI/user/lab/session.jsp#L686-L709)에 실패해도 별도 알림이 없어 답변을 받은 뒤 다시 열었을 때 기록이 없을 수 있습니다.
- **API 경로** · [web.xml](WEB-INF/web.xml)에서 `/AI/api/ai-tools/*`, `/AI/api/news/*`, `/AI/api/rankings/*`, `/AI/api/lab-sessions/*` 매핑을 확인할 수 있습니다.
- **세션 기반 인증**: 사용자·관리자 분리 인증, OAuth 로그인 지원
- **보안 필터 기반 배포**: CSP, X-Frame-Options, Rate Limit, Sitemap/robots 운영

| 실습 이력 요청 | 동작 |
|---|---|
| `POST /AI/api/lab-sessions/` | 로그인한 계정에 실습 내용 저장 |
| `GET /AI/api/lab-sessions/history` | 최근 기록 조회. `projectId`로 범위를 좁히고 `limit`으로 개수를 지정합니다. |
| `GET /AI/api/lab-sessions/latest` | `projectId`가 가리키는 프로젝트에서 가장 최근 기록 한 건 조회 |

[실습 이력 테이블](AI/database/migrations/20260311_create_lab_sessions.sql)에는 질문과 답변도 저장됩니다. 실습에는 공개 가능한 예시를 사용하세요.

---

## 프로젝트 구조

```text
ROOT/
├── AI/
│   ├── admin/                  # 관리자 페이지
│   │   ├── auth/               # 로그인/로그아웃
│   │   ├── dashboard.jsp       # 관리자 대시보드
│   │   ├── orders/             # 주문 관리
│   │   ├── tools/              # AI 도구 관리
│   │   ├── users/              # 사용자 관리
│   │   ├── packages/           # 구독 플랜 관리
│   │   ├── categories/         # 카테고리 관리
│   │   ├── admins/             # 관리자 계정 관리
│   │   └── layout/             # 공통 레이아웃 (sidebar, topbar 등)
│   ├── api/                    # JSP 기반 API 엔드포인트
│   │   ├── chat.jsp            # AI 실행 API
│   │   ├── subscribe.jsp       # 구독 처리
│   │   └── ...
│   ├── error/                  # 에러 페이지
│   │   ├── 403.jsp
│   │   ├── 404.jsp
│   │   └── 500.jsp
│   ├── user/                   # 사용자 페이지
│   │   ├── home.jsp            # 메인 홈
│   │   ├── news/               # 뉴스 페이지
│   │   ├── tools/
│   │   │   ├── navigator.jsp   # AI 도구 탐색기
│   │   │   ├── detail.jsp      # AI 도구 상세
│   │   │   ├── compare.jsp     # 비교
│   │   │   └── rankings.jsp    # 랭킹/차트
│   │   ├── lab/
│   │   │   ├── index.jsp       # 실습 랩 목록
│   │   │   ├── detail.jsp      # 실습 프로젝트 상세
│   │   │   ├── session.jsp     # 실습 세션
│   │   │   └── playground.jsp  # 자유 실습
│   │   ├── pricing.jsp         # 요금제
│   │   ├── checkout.jsp        # 결제
│   │   ├── mypage.jsp          # 마이페이지
│   │   ├── login.jsp           # 로그인
│   │   └── signup.jsp          # 회원가입
│   ├── partials/               # 공통 컴포넌트
│   │   ├── header.jsp
│   │   └── footer.jsp
│   ├── assets/
│   │   ├── css/                # 스타일시트
│   │   ├── js/                 # JavaScript
│   │   └── img/                # 이미지·아이콘
│   └── database/               # DB 스키마 및 마이그레이션
│       ├── migrations/
│       └── seed/
├── WEB-INF/
│   ├── src/                    # Java 소스
│   │   ├── constants/          # 상수
│   │   ├── dao/                # DAO 클래스
│   │   ├── db/                 # DB 연결 관리
│   │   ├── dto/                # API 응답 DTO
│   │   ├── filter/             # 필터 (보안, Rate Limiting 등)
│   │   ├── listener/           # 앱 종료/정리 리스너
│   │   ├── model/              # 모델 클래스
│   │   ├── servlet/            # 서블릿
│   │   └── util/               # 유틸리티
│   ├── classes/                # 컴파일 산출물 (Git 제외)
│   └── web.xml                 # 서블릿/필터 설정
├── docs/                       # 프로젝트 문서
│   ├── guides/                 # 작업/운영 가이드
│   ├── plans/                  # 전략/개선 계획
│   ├── tasks/                  # 개발 작업 목록
│   ├── DEPLOYMENT.md           # 배포 가이드
│   ├── AI-WORKFLOW-LAB-IMPROVEMENT-PLAN.md
│   └── REFACTORING_REPORT.md
├── uploads/                    # 런타임 업로드 (.gitkeep만 추적)
└── README.md
```

---

## 설치 및 실행

### 필수 요구사항

아래는 Linux에서 Tomcat의 `ROOT`에 프로젝트를 배치한 경우의 설정 예시입니다. 빈 환경에서는 먼저 라이브러리와 기존 사용자 테이블을 준비해야 합니다.

- Java 11 JDK
- Apache Tomcat 9 (`javax.servlet` 사용)
- MySQL 8과 MySQL Connector/J
- [Git 제외 목록](.gitignore)에 들어 있는 `WEB-INF/lib/`의 JAR 파일은 별도로 준비합니다. 위 표의 HikariCP, Gson, BCrypt, SLF4J 등 프로젝트가 참조하는 라이브러리를 확인하세요.

[AI 도우미](AI/api/chat.jsp)가 외부 모델을 호출하려면 사용자 API 키 또는 서버의 `ANTHROPIC_API_KEY`가 필요합니다. DB 연결 설정과 외부 모델 인증은 별개입니다.

### 1. 데이터베이스 설정

아래 예시는 로컬 개발용입니다. 먼저 MySQL에 접속합니다.

```bash
# MySQL 접속
mysql -u root -p
```

```sql
# 데이터베이스 및 사용자 생성
CREATE DATABASE ai_navigator CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'aiworkflow'@'localhost' IDENTIFIED BY 'your_secure_password';
GRANT ALL PRIVILEGES ON ai_navigator.* TO 'aiworkflow'@'localhost';
FLUSH PRIVILEGES;
```

### 2. 환경 변수 설정 (systemd)

```bash
# /etc/systemd/system/tomcat9.service.d/env.conf 생성
sudo mkdir -p /etc/systemd/system/tomcat9.service.d
sudo tee /etc/systemd/system/tomcat9.service.d/env.conf > /dev/null << 'EOF'
[Service]
Environment="ENVIRONMENT=production"
Environment="DB_URL=jdbc:mysql://localhost:3306/ai_navigator?serverTimezone=UTC"
Environment="DB_USER=aiworkflow"
Environment="DB_PASSWORD=your_secure_password"
Environment="ENCRYPTION_KEY=your_32_plus_char_random_secret"
Environment="ANTHROPIC_API_KEY="
EOF

sudo systemctl daemon-reload
```

### 3. DB 마이그레이션 적용

[기본 스키마](AI/database/ai_workflow_lab_schema.sql)는 `users(id)`를 참조하며 사용자 테이블을 만들지 않습니다. 새 데이터베이스라면 관련 사용자 스키마를 먼저 준비하세요. 기존 DB에서는 이미 적용한 마이그레이션을 확인하고 필요한 파일만 적용합니다.
```bash
cd /var/lib/tomcat9/webapps/ROOT

mysql -u aiworkflow -p ai_navigator < AI/database/ai_workflow_lab_schema.sql

# 미적용 파일만 있는 경우의 실행 예시
for f in AI/database/migrations/*.sql; do
  mysql -u aiworkflow -p ai_navigator < "$f" || break
done
```

### 4. Java 클래스 컴파일

```bash
cd /var/lib/tomcat9/webapps/ROOT
mkdir -p WEB-INF/classes
javac -encoding UTF-8 \
  -cp "WEB-INF/lib/*:/usr/share/tomcat9/lib/*:WEB-INF/classes" \
  -d WEB-INF/classes \
  $(find WEB-INF/src -name "*.java")
```

### 5. Tomcat 시작

```bash
sudo systemctl restart tomcat9
```

### 6. 접속 확인

| 경로 | 설명 |
|---|---|
| `http://localhost:8080/` | 메인 홈 (리다이렉트) |
| `http://localhost:8080/AI/user/home.jsp` | 사용자 홈 |
| `http://localhost:8080/AI/user/tools/navigator.jsp` | AI 도구 탐색기 |
| `http://localhost:8080/AI/user/tools/rankings.jsp` | AI 랭킹 |
| `http://localhost:8080/AI/user/lab/index.jsp` | 실습 랩 |
| `http://localhost:8080/AI/user/lab/playground.jsp` | Playground |
| `http://localhost:8080/AI/admin/auth/login.jsp` | 관리자 로그인 |
| `http://localhost:8080/sitemap.xml` | 사이트맵 |

---

## 주요 Java 클래스

| 클래스 | 역할 |
|---|---|
| `db.DBConnect` | HikariCP 커넥션 풀 관리, 환경변수 기반 설정 |
| `dao.AIToolDAO` | AI 도구 CRUD, 검색, 추천 |
| `dao.LabProjectDAO` | 실습 프로젝트 CRUD, 필터링 |
| `dao.UserDAO` | 사용자 CRUD, 인증 |
| `servlet.AIToolServlet` | `/AI/api/ai-tools/*` REST API |
| `servlet.NewsServlet` | 뉴스 목록/상세 API |
| `servlet.RankingServlet` | 랭킹/상승 도구/벤치마크 API |
| `servlet.PaymentServlet` | 결제 및 주문 처리 API |
| `servlet.SubscriptionServlet` | 구독 상태 API |
| `servlet.UserAPIKeyServlet` | 사용자 API 키 저장/조회 API |
| `servlet.LabSessionServlet` | 실습 실행 이력 API |
| `servlet.SitemapServlet` | `sitemap.xml` 동적 생성 |
| `filter.SecurityHeadersFilter` | 보안 헤더 필터 |
| `filter.RateLimitFilter` | IP 기반 Rate Limiting (로그인 5회/분, 일반 60회/분) |
| `util.EncryptionUtil` | API 키 AES-GCM 암호화/복호화 |
| `util.PasswordUtil` | BCrypt 비밀번호 해싱 |
| `util.EscapeUtil` | XSS 방지 HTML 이스케이프 |
| `util.CSRFUtil` | CSRF 토큰 생성·검증 |
| [`dao.AIToolDAO`](WEB-INF/src/dao/AIToolDAO.java) | 도구 조회와 검색에 쓰는 데이터 접근 코드 |

---

## 보안

- **DB 연결 설정** · [DBConnect](WEB-INF/src/db/DBConnect.java)는 개발 모드가 아닐 때 `DB_URL`, `DB_USER`, `DB_PASSWORD` 중 하나라도 없으면 초기화를 중단합니다.
- **Session Fixation 방지**: 로그인·회원가입 시 `session.invalidate()` 후 세션 재생성
- **화면 출력** · HTML 이스케이프에 `EscapeUtil.escapeHtml()` 사용
- **CSRF 보호**: 폼 제출 시 토큰 검증
- **Rate Limiting**: IP 기반 요청 제한 (로그인 5회/분, 일반 60회/분)
- **보안 헤더**: `X-Content-Type-Options`, `X-Frame-Options`, `CSP` 자동 적용
- **API 키 암호화 저장**: 사용자 BYOK API 키를 AES-GCM으로 암호화 후 DB 저장 (`EncryptionUtil`)
- **역할 기반 접근 제어**: 사용자 / 관리자 / Superadmin 분리

---

## Git 저장소 기준

- 추적 권장: `AI/`, `WEB-INF/src/`, `WEB-INF/web.xml`, `docs/`, `README.md`, `.gitignore`
- 추적 제외: `WEB-INF/classes/`, `uploads/` 실제 파일, 로그, 임시파일, IDE 설정
- 문서 정리 기준:
  - 작업/운영 가이드: `docs/guides/`
  - 전략/계획: `docs/plans/`
  - 작업 목록: `docs/tasks/`

---

## 라이선스

이 프로젝트는 포트폴리오 목적으로 제작되었습니다.

## 작성자

- **박진영**
- GitHub: [AI-Workflow-Lab](https://github.com/zln02/AI-Workflow-Lab)
