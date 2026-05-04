# 📊 취업 스펙 인식 설문조사 대시보드

> 취준생이 인식하는 취업 스펙의 중요도와 실효성을 40문항으로 분석하는 인터랙티브 웹 대시보드

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.app/new/template)

---

## ✨ 주요 기능

| 기능 | 설명 |
|---|---|
| 📝 40문항 설문 | 8개 카테고리 × 5문항 (단일선택·척도·다중선택·서술형) |
| 📊 개인 결과 대시보드 | 레이더 차트·수평 막대·괴리 분석·AI 인사이트 |
| 🔐 관리자 패널 | 전체 응답 집계·세션별 상세 보기·집계 리포트 생성 |
| 💾 로컬 스토리지 | 브라우저에 응답 누적 저장 (최대 200건) |

## 📂 설문 카테고리

1. 👤 기본 정보
2. 🎓 학력 & 학점
3. 🌐 어학 & 글로벌 역량
4. 💼 인턴십 & 실무 경험
5. 📜 자격증
6. 📁 포트폴리오 & 프로젝트
7. 🏆 대외활동 & 공모전
8. 💭 취업 시장 인식 & 제언

## 🚀 로컬 실행

```bash
# 의존성 설치
npm install

# 서버 시작
npm start
# → http://localhost:3000
```

## 🚂 Railway 배포

### 방법 1 — Railway CLI

```bash
# Railway CLI 설치
npm install -g @railway/cli

# 로그인
railway login

# 프로젝트 초기화 및 배포
railway init
railway up
```

### 방법 2 — GitHub 연동 (권장)

1. 이 저장소를 GitHub에 푸시
2. [railway.app](https://railway.app) → **New Project** → **Deploy from GitHub repo**
3. 저장소 선택 → 자동 배포 완료
4. **Settings → Domains**에서 공개 URL 확인

### 방법 3 — railway.toml 자동 설정

`railway.toml`이 포함되어 있어 별도 설정 없이 자동 감지·배포됩니다.

## 🔐 관리자 접속

헤더 우측 상단 **🔐 관리자** 버튼 → 비밀번호: `12345`

> ⚠️ 실제 운영 시 비밀번호를 변경하거나 환경 변수로 관리하세요.

## 🛠 기술 스택

- **Frontend**: Vanilla HTML/CSS/JS (의존성 無)
- **Charts**: Chart.js 4.4.1 (CDN)
- **Fonts**: Noto Sans KR, DM Serif Display, DM Mono (Google Fonts)
- **Backend**: Node.js + Express
- **Hosting**: Railway

## 📁 프로젝트 구조

```
spec-survey/
├── public/
│   └── index.html      # 단일 페이지 앱 (설문 + 결과 + 관리자)
├── server.js           # Express 정적 파일 서버
├── package.json
├── railway.toml        # Railway 배포 설정
└── README.md
```

## 📄 라이선스

MIT
