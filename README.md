# SAMPLE_KEYCLOAK

Keycloak을 사용한 커스텀 로그인 테마 프로젝트입니다.

## 📁 프로젝트 구조

```
SAMPLE_KEYCLOAK/
├── themes/
│   └── custom-theme/
│       └── login/
│           ├── resources/
│           │   ├── css/
│           │   │   └── login.css
│           │   └── img/
│           ├── login.ftl
│           └── theme.properties
├── docker-compose.yaml
├── .env.local
├── .env.dev
├── .env.prod
└── README.md
```

## 🚀 시작하기

### 사전 요구사항

- Docker 및 Docker Compose 설치
- `.env.local` 파일 생성 (아래 참고)

### 환경 변수 설정

프로젝트 루트에 `.env.local` 파일을 생성하고 다음 내용을 추가하세요:

```env
PROJECT_NAME=sample_keycloak
```

## 🐳 Docker 컨테이너 사용 방법

### 1. 컨테이너 시작

```bash
# 기본 방법 (.env.local 자동 인식)
docker-compose up -d

# 환경변수 파일 명시적 지정
docker-compose --env-file .env.local up -d

# 개발 환경
docker-compose --env-file .env.dev up -d

# 운영 환경
docker-compose --env-file .env.prod up -d
```

### 2. 컨테이너 중지

```bash
# 기본 방법
docker-compose down

# 환경변수 파일 명시적 지정
docker-compose --env-file .env.local down
```

### 3. 컨테이너 재시작

```bash
# 기본 방법
docker-compose restart

# 환경변수 파일 명시적 지정
docker-compose --env-file .env.local restart
```

### 4. 로그 확인

```bash
# 전체 로그 보기
docker-compose logs -f

# auth 서비스 로그만 보기
docker-compose logs -f auth

# 환경변수 파일 지정하여 로그 보기
docker-compose --env-file .env.local logs -f
```

### 5. 컨테이너 및 볼륨 완전 삭제

```bash
# 기본 방법
docker-compose down -v

# 환경변수 파일 명시적 지정
docker-compose --env-file .env.local down -v
```

## 🔐 Keycloak 접속 정보

컨테이너 시작 후 아래 정보로 접속할 수 있습니다:

- **URL**: http://localhost:8880/auth
- **관리자 계정**:
  - Username: `admin`
  - Password: `sampleAdmin`

## 🎨 커스텀 테마 구성하기

### 테마 구조 설명

커스텀 테마는 `themes/custom-theme/login/` 디렉토리에 구성됩니다:

- **login.ftl**: 로그인 페이지의 HTML 템플릿
- **theme.properties**: 테마 설정 파일
- **resources/css/login.css**: 커스텀 CSS 스타일
- **resources/img/**: 이미지 파일 (로고, 배경 등)

### 테마 적용 방법

1. **테마 파일 수정**
   - `themes/custom-theme/login/` 하위 파일들을 원하는 대로 수정합니다.
   - CSS, 이미지, HTML 템플릿을 커스터마이징할 수 있습니다.

2. **컨테이너 재시작**
   ```bash
   docker-compose restart
   ```

3. **Keycloak Admin Console에서 테마 적용**
   - http://localhost:8880/auth/admin 접속
   - 좌측 메뉴에서 **Realm Settings** 선택
   - **Themes** 탭 클릭
   - **Login Theme** 드롭다운에서 `custom-theme` 선택
   - **Save** 버튼 클릭
![image](./doc/img/theme_settings.png)


4. **테마 확인**
   - 로그아웃 후 로그인 페이지에서 적용된 커스텀 테마를 확인합니다.
![image](./doc/img/custom-theme.png)
### 테마 개발 팁

#### CSS 수정
`themes/custom-theme/login/resources/css/login.css` 파일에서 스타일을 수정할 수 있습니다:

```css
/* 예시: 로그인 박스 스타일 변경 */
.login-pf-page {
    background-color: #f5f5f5;
}

#kc-form-login {
    border-radius: 8px;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}
```

#### 로고 변경
1. `themes/custom-theme/login/resources/img/` 폴더에 로고 이미지 추가
2. `login.ftl` 또는 CSS에서 이미지 경로 참조:
   ```html
   <img src="${url.resourcesPath}/img/your-logo.png" alt="Logo" />
   ```

#### 템플릿 수정
`login.ftl` 파일에서 HTML 구조를 수정할 수 있습니다. Keycloak은 FreeMarker 템플릿 엔진을 사용합니다.

## 🔧 문제 해결

### 테마가 적용되지 않을 때

1. 브라우저 캐시 삭제 (Ctrl + Shift + Delete)
2. 컨테이너 재시작
   ```bash
   docker-compose restart
   ```
3. Keycloak Admin Console에서 테마 재선택

### 로그 레벨 변경

`docker-compose.yaml`의 `--log-level` 옵션을 수정:
```yaml
- --log-level=INFO  # TRACE 대신 INFO로 변경
```

### 포트 충돌 시

`docker-compose.yaml`의 포트를 변경:
```yaml
ports:
  - 9090:8080  # 8880 대신 다른 포트 사용
```

## 📚 참고 자료

- [Keycloak 공식 문서](https://www.keycloak.org/documentation)
- [Keycloak 테마 개발 가이드](https://www.keycloak.org/docs/latest/server_development/#_themes)
- [FreeMarker 문법](https://freemarker.apache.org/docs/)
