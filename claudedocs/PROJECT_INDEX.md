# 📋 YouTube Creator Workflow Automation - 프로젝트 인덱스

> **생성일**: 2025-10-18
> **프로젝트 버전**: v1.0
> **문서 타입**: 종합 프로젝트 인덱스

---

## 🎯 프로젝트 개요

### 프로젝트명
**YouTube Creator Metadata Optimizer** (유튜브 크리에이터 메타데이터 최적화 도구)

### 핵심 목적
유튜브 크리에이터들의 반복적인 메타데이터 최적화 작업을 자동화하여 콘텐츠 제작에 집중할 수 있도록 돕는 무료 웹 서비스

### 타겟 사용자
- 구독자 1천~10만명의 중소 유튜브 크리에이터
- 메타데이터 최적화에 시간을 많이 투자하는 크리에이터
- YouTube 마케팅 초보자

### 핵심 가치 제안
- ⏱️ **시간 절약**: 제목/설명/태그 최적화 시간 80% 단축
- 📈 **성과 향상**: 개인 채널 데이터 기반 맞춤형 최적화로 평균 클릭률 20% 향상 목표
- 🎯 **사용 편의성**: 복잡한 분석 없이 원클릭으로 최적화된 메타데이터 생성

---

## 📁 프로젝트 구조

### 현재 파일 구조
```
YouTube Creator Workflow Automation v1/
├── index.html                          # 메인 애플리케이션 (HTML + CSS + JS 통합)
├── README.md                           # 프로젝트 설명 및 사용 가이드
├── youtube_optimizer_prd.md            # 제품 요구사항 문서 (PRD)
├── project_readme.md                   # 프로젝트 README (중복)
├── development_rules.md                # 개발 규칙 및 가이드라인
├── vercel.json                         # Vercel 배포 설정
├── 광고 코드.txt                        # Google AdSense 광고 코드
├── Prompt.txt                          # AI 프롬프트 관련 메모
│
├── Assets/
│   ├── logo.png                        # SDI 로고 (메인)
│   ├── logo.svg                        # SVG 로고
│   ├── logo_old.png                    # 이전 버전 로고
│   ├── favicon.png                     # 파비콘
│   ├── white@2x.png                    # 흰색 로고 (고해상도)
│   └── black@2x.png                    # 검정 로고 (고해상도)
│
└── claudedocs/                         # Claude 생성 문서 (본 문서 위치)
    └── PROJECT_INDEX.md                # 이 문서
```

### 계획된 구조 (PRD 기준)
```
youtube-optimizer/
├── frontend/
│   ├── index.html
│   ├── css/
│   │   ├── style.css
│   │   └── responsive.css
│   ├── js/
│   │   ├── app.js
│   │   ├── youtube-auth.js
│   │   └── ui-components.js
│   └── assets/
│       ├── images/
│       └── fonts/
├── backend/
│   ├── server.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── optimize.js
│   │   └── analytics.js
│   ├── models/
│   │   ├── User.js
│   │   └── OptimizationHistory.js
│   ├── services/
│   │   ├── gemini.js
│   │   ├── youtube.js
│   │   └── optimizer.js
│   └── middleware/
│       ├── auth.js
│       └── rateLimit.js
└── docs/
    ├── PRD.md
    ├── API.md
    └── DEPLOYMENT.md
```

**⚠️ 중요**: 현재는 단일 HTML 파일로 구현되어 있으며, 백엔드가 없는 프론트엔드 전용 애플리케이션입니다.

---

## 🛠 기술 스택

### 프론트엔드
| 기술 | 버전 | 용도 | 로드 방식 |
|------|------|------|-----------|
| **HTML5** | - | 마크업 | 직접 작성 |
| **CSS3** | - | 스타일링 | `<style>` 태그 인라인 |
| **JavaScript** | ES6+ | 비즈니스 로직 | `<script>` 태그 인라인 |
| **Bootstrap** | 5.3.0 | 반응형 UI 프레임워크 | CDN |
| **Font Awesome** | 6.4.0 | 아이콘 | CDN |
| **Google Fonts** | - | Noto Sans KR 폰트 | CDN |

### APIs & 서비스
| API/서비스 | 목적 | 상태 | 키 관리 |
|-----------|------|------|---------|
| **Google Gemini API** | AI 텍스트 생성 (제목 최적화) | ✅ 통합 완료 | localStorage |
| **YouTube Data API v3** | 채널 데이터 분석 | 🚧 계획됨 | localStorage |
| **Google AdSense** | 수익화 | ✅ 통합 완료 | `ca-pub-8057197445850296` |
| **Google Analytics 4** | 사용자 분석 | 📋 계획됨 | - |

### 배포 플랫폼
- **현재**: Vercel (프론트엔드 정적 호스팅)
- **계획**:
  - Frontend: Netlify 또는 Vercel
  - Backend: Railway 또는 Render
  - Database: MongoDB Atlas

---

## 🎨 주요 기능

### ✅ 구현 완료
1. **🤖 AI 제목 최적화**
   - 위치: `index.html:1574` (`startOptimization` 함수)
   - 입력: 원본 제목
   - 출력: 3가지 최적화된 제목 제안 + 예상 CTR + 신뢰도 점수
   - API: Google Gemini Pro
   - 특징: 경쟁사 분석, 트렌드 키워드 반영, 이모지 활용

2. **🏷️ 스마트 태그 생성**
   - 위치: `index.html:1650+` (`displayResults` 함수 내)
   - 입력: 최적화된 제목
   - 출력: 상위 10개 관련 태그 (중요도 순위 포함)
   - 특징: 한 번 클릭으로 전체 복사 가능

3. **⏰ 최적 업로드 시간 추천**
   - 위치: `index.html:1650+` (`displayResults` 함수 내)
   - 출력: 요일별 최적 시간대 + 분석 근거
   - 특징: 구독자 활동 패턴 기반 (현재는 더미 데이터)

4. **🔑 API 키 관리**
   - 위치: API 설정 모달
   - 저장소: `localStorage`
   - 지원 API: YouTube Data API, Gemini API
   - 특징: 비밀번호 토글, 실시간 유효성 검증

5. **📱 완전 반응형 디자인**
   - 브레이크포인트: 576px, 768px, 992px, 1200px
   - 모바일 최적화: 광고 배치 조정, 터치 친화적 UI

6. **💰 Google AdSense 통합**
   - 상단, 중간, 사이드바 광고 영역
   - 모바일에서 사이드바 광고 자동 숨김

### 🚧 계획 중 (Phase 2)
- [ ] 설명란 최적화 템플릿
- [ ] 썸네일 A/B 테스트
- [ ] 경쟁 채널 벤치마킹
- [ ] YouTube OAuth 2.0 실제 연동
- [ ] 백엔드 서버 구축
- [ ] 데이터베이스 연동 (최적화 히스토리 저장)

---

## 🏗 아키텍처

### 현재 아키텍처
```
┌─────────────────────────────────────────────┐
│         Single Page Application            │
│              (index.html)                   │
├─────────────────────────────────────────────┤
│                                             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐ │
│  │   HTML   │  │   CSS    │  │    JS    │ │
│  │  (마크업) │  │ (스타일)  │  │  (로직)  │ │
│  └──────────┘  └──────────┘  └──────────┘ │
│                                             │
│  ┌─────────────────────────────────────┐  │
│  │      Client-Side State              │  │
│  │  - localStorage (API 키)            │  │
│  │  - sessionStorage (임시 데이터)     │  │
│  └─────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
                     │
                     ▼
        ┌────────────────────────┐
        │   External APIs        │
        ├────────────────────────┤
        │ • Google Gemini API    │
        │ • YouTube Data API     │
        │ • Google AdSense       │
        └────────────────────────┘
```

### 계획된 아키텍처 (Full Stack)
```
┌──────────────┐     HTTPS     ┌──────────────┐
│   Frontend   │ ◄────────────► │   Backend    │
│  (Vercel)    │                │  (Railway)   │
└──────────────┘                └──────────────┘
      │                                │
      │                                │
      ▼                                ▼
┌──────────────┐                ┌──────────────┐
│  CDN Assets  │                │   MongoDB    │
│ (Bootstrap,  │                │   Atlas      │
│  FontAwesome)│                └──────────────┘
└──────────────┘
```

---

## 💻 핵심 코드 구조

### JavaScript 함수 맵

#### 초기화 및 설정
| 함수명 | 위치 | 설명 |
|--------|------|------|
| `initializeApp()` | 1403 | 앱 초기화, 이벤트 리스너 설정 |
| `loadApiKeys()` | 1409 | localStorage에서 API 키 로드 |
| `updateAPIStatus()` | 1414 | API 설정 상태 UI 업데이트 |
| `setupEventListeners()` | 1433 | 모든 버튼/입력 이벤트 바인딩 |

#### API 관리
| 함수명 | 위치 | 설명 |
|--------|------|------|
| `testAPIKeys()` | 1468 | API 키 유효성 검증 (async) |
| `saveAPIKeys()` | 1510 | API 키를 localStorage에 저장 |
| `togglePasswordField()` | 1458 | API 키 표시/숨김 토글 |

#### YouTube 연동
| 함수명 | 위치 | 설명 |
|--------|------|------|
| `handleYouTubeLogin()` | 1530 | YouTube 로그인 처리 |
| `simulateYouTubeLogin()` | 1536 | YouTube 로그인 시뮬레이션 (개발용) |

#### 최적화 기능
| 함수명 | 위치 | 설명 |
|--------|------|------|
| `handleOptimization()` | 1557 | 최적화 프로세스 시작 (async) |
| `startOptimization(title)` | 1574 | Gemini API 호출하여 제목 최적화 (async) |
| `displayResults()` | 1649 | 최적화 결과 UI 렌더링 |

#### UI/UX 헬퍼
| 함수명 | 위치 | 설명 |
|--------|------|------|
| `showStatusMessage()` | 1628 | 상태 메시지 표시 |
| `hideStatusMessage()` | 1634 | 상태 메시지 숨김 |
| `showErrorMessage()` | 1788 | 에러 메시지 표시 |
| `showSuccessMessage()` | 1797 | 성공 메시지 표시 |
| `copyToClipboard()` | 1782 | 클립보드 복사 기능 |

#### 분석 및 추적
| 함수명 | 위치 | 설명 |
|--------|------|------|
| `trackOptimization()` | 1817 | 최적화 이벤트 GA 추적 |
| `trackAPITest()` | 1827 | API 테스트 이벤트 GA 추적 |

### CSS 디자인 시스템

#### CSS 변수 (Design Tokens)
```css
--primary-gradient: linear-gradient(135deg, #ff4757, #ff3742)
--secondary-gradient: linear-gradient(135deg, #5f27cd, #341f97)
--accent-gradient: linear-gradient(135deg, #00d2d3, #54a0ff)
--border-radius-sm: 8px
--border-radius-md: 16px
--border-radius-lg: 24px
--spacing-{xs|sm|md|lg|xl}: 4px | 8px | 16px | 24px | 32px
--shadow-{sm|md|lg|xl}: 계층별 그림자 효과
```

#### 주요 컴포넌트 클래스
```
.glass-card            # 유리 효과 카드
.feature-card          # 기능 소개 카드
.optimizer-form        # 최적화 폼 컨테이너
.optimizer-form__input # BEM 방식 입력 필드
.optimizer-form__button# BEM 방식 버튼
.result-section        # 결과 표시 영역
.result-item           # 개별 결과 항목
.tag-item              # 태그 뱃지
.ad-container          # 광고 영역
```

---

## 🔐 보안 및 데이터 관리

### API 키 저장
```javascript
// localStorage 구조
{
  "youtube_api_key": "AIza...",      // YouTube Data API 키
  "gemini_api_key": "AIza..."        // Gemini API 키
}
```

### 보안 고려사항
✅ **현재 구현**:
- API 키는 localStorage에 저장 (클라이언트 측)
- 입력 검증: 제목 길이 제한 (200자)
- HTTPS 강제 (Vercel 배포 시 자동)

⚠️ **개선 필요**:
- API 키를 환경변수로 이동 (백엔드 구축 시)
- XSS 방지 (현재 `textContent` 사용으로 기본 방어)
- CORS 설정 (백엔드 구축 시)
- Rate Limiting (백엔드 구축 시)
- Input Sanitization 강화

### 개인정보 처리
- **수집 정보**: 없음 (현재 버전)
- **계획된 수집**: YouTube 채널 ID, 채널명, 구독자 수 (공개 정보만)
- **GDPR/개인정보보호법 준수**: 계획됨

---

## 📊 수익 모델

### Google AdSense 통합
- **Client ID**: `ca-pub-8057197445850296`
- **광고 위치**:
  1. 상단 광고 (자동 광고)
  2. 좌측 사이드바 (160x600, 데스크톱만)
  3. 우측 사이드바 (160x600, 데스크톱만)
  4. 중간 인아티클 광고 (in-article, fluid)
  5. 하단 광고 (계획)

- **예상 수익**: 월 방문자 10,000명 기준 $50-200

### 향후 수익 모델 (Phase 3)
- [ ] 프리미엄 기능 (유료 플랜)
- [ ] 고급 분석 리포트
- [ ] 무제한 최적화 요청
- [ ] 개인화된 컨설팅

---

## 🎯 성공 지표 (KPI)

### 출시 후 3개월 목표
| 지표 | 목표 값 | 추적 방법 |
|------|---------|-----------|
| 월 활성 사용자 (MAU) | 1,000명 | Google Analytics |
| 평균 세션 시간 | 5분 | Google Analytics |
| 재방문율 | 40% | Google Analytics |
| 제목 최적화 사용률 | 80% | 커스텀 이벤트 |
| 사용자 만족도 | 4.0/5.0 | 설문조사 |
| 추천 의향 | 70% | NPS 조사 |

### 성능 지표
| 지표 | 목표 값 | 현재 상태 |
|------|---------|-----------|
| First Contentful Paint | < 2초 | 측정 필요 |
| Largest Contentful Paint | < 3초 | 측정 필요 |
| Time to Interactive | < 4초 | 측정 필요 |
| Cumulative Layout Shift | < 0.1 | 측정 필요 |
| Lighthouse 점수 | 90+ | 측정 필요 |

---

## 🚀 배포 정보

### Vercel 설정
```json
// vercel.json
{
  "routes": [
    { "src": "/.*", "dest": "/index.html" }
  ]
}
```

### 환경변수 (계획)
```bash
# Google APIs
YOUTUBE_API_KEY=your_youtube_api_key
GEMINI_API_KEY=AIzaSyDBe0JCBmlce0jVlhyXpp08pXiLbW9G7bw

# Google OAuth (Phase 2)
GOOGLE_CLIENT_ID=your_client_id
GOOGLE_CLIENT_SECRET=your_client_secret

# Database (Phase 2)
MONGODB_URI=mongodb://localhost:27017/youtube-optimizer

# Server
PORT=3000
NODE_ENV=development

# AdSense
ADSENSE_CLIENT_ID=ca-pub-8057197445850296
```

### 배포 워크플로우
1. **개발**: 로컬 Live Server (VS Code)
2. **스테이징**: Vercel Preview 배포
3. **프로덕션**: Vercel Production 배포 (main 브랜치)

---

## 🧪 테스트 전략

### 현재 상태
- ⚠️ **테스트 없음** - 수동 테스트만 진행

### 계획된 테스트
```javascript
// 단위 테스트 (예시)
describe('Title Optimization', () => {
  test('should return 3 optimized titles', async () => {
    const result = await optimizeTitle('오늘 요리해봤어요');
    expect(result).toHaveLength(3);
  });

  test('should handle empty input', async () => {
    await expect(optimizeTitle('')).rejects.toThrow();
  });
});

// E2E 테스트 (예시)
test('Complete optimization workflow', async ({ page }) => {
  await page.goto('/');
  await page.fill('#originalTitle', '테스트 제목');
  await page.click('#optimizeBtn');
  await expect(page.locator('#resultSection')).toBeVisible();
});
```

---

## 📝 개발 규칙 (development_rules.md 기반)

### 코딩 컨벤션
- **HTML**: 시맨틱 태그 사용, 필수 메타태그 포함
- **CSS**: BEM 방법론, CSS 변수 활용, 모바일 우선 반응형
- **JavaScript**: ES6+, async/await, 함수명은 동사로 시작, 상수는 대문자

### 품질 기준
- ESLint 규칙 100% 통과 (계획)
- 테스트 커버리지 80% 이상 (계획)
- 함수당 최대 20줄 제한
- 순환 복잡도 10 이하

### Git 워크플로우
```
main        # 프로덕션
├── develop # 개발 통합
├── feature/title-optimization
├── feature/youtube-integration
└── hotfix/urgent-bug-fix
```

### 커밋 메시지 규칙
```
feat: YouTube OAuth 인증 기능 추가
fix: 제목 최적화 버그 수정
docs: README 업데이트
style: 코드 포맷팅
refactor: 최적화 로직 리팩토링
test: E2E 테스트 추가
chore: 빌드 설정 변경
```

---

## ⚠️ 알려진 이슈 및 제한사항

### 현재 이슈
1. **백엔드 없음**: 모든 로직이 클라이언트 측에서 실행
2. **API 키 노출**: localStorage에 저장되어 보안 취약
3. **YouTube 연동 미구현**: 현재는 시뮬레이션만 가능
4. **데이터 영속성 없음**: 최적화 히스토리 저장 불가
5. **테스트 부재**: 자동화된 테스트 없음

### 브라우저 호환성
- ✅ Chrome, Edge, Firefox, Safari (최신 버전)
- ⚠️ IE11 미지원
- ✅ 모바일 브라우저 (iOS Safari, Chrome Mobile)

---

## 📚 관련 문서

### 프로젝트 문서
- **README.md**: 프로젝트 개요, 설치 방법, 사용법
- **youtube_optimizer_prd.md**: 제품 요구사항 문서 (PRD)
- **development_rules.md**: 개발 규칙 및 가이드라인
- **project_readme.md**: README 중복 파일

### 외부 참조
- [Google Gemini API 문서](https://ai.google.dev/gemini-api/docs)
- [YouTube Data API v3 문서](https://developers.google.com/youtube/v3)
- [Bootstrap 5 문서](https://getbootstrap.com/docs/5.3/)
- [Font Awesome 아이콘](https://fontawesome.com/icons)

---

## 🗓 개발 로드맵

### Phase 1 - MVP (완료)
- [x] 기본 UI/UX 디자인
- [x] Google Gemini API 연동
- [x] 제목 최적화 기능
- [x] 태그 생성 기능
- [x] 업로드 시간 추천 (더미 데이터)
- [x] Google AdSense 통합
- [x] 반응형 디자인

### Phase 2 - Backend 통합 (진행 중)
- [ ] Node.js + Express 백엔드 구축
- [ ] MongoDB 데이터베이스 연동
- [ ] YouTube OAuth 2.0 실제 연동
- [ ] API 라우트 구현 (auth, optimize, analytics)
- [ ] Rate Limiting 및 보안 강화
- [ ] 최적화 히스토리 저장 기능

### Phase 3 - 고급 기능 (계획)
- [ ] 설명란 최적화
- [ ] 썸네일 A/B 테스트
- [ ] 경쟁 채널 분석
- [ ] 프리미엄 기능 (유료 플랜)
- [ ] 모바일 앱 개발
- [ ] 다국어 지원

---

## 👥 팀 및 연락처

### 프로젝트 매니저
- GitHub: [@Mohwan-1](https://github.com/Mohwan-1)
- Repository: [YouTube-Creator-Workflow-Automation](https://github.com/Mohwan-1/YouTube-Creator-Workflow-Automation-v1)

### 문의
- Email: support@yourdomain.com (업데이트 필요)
- GitHub Issues: [Issue 생성](https://github.com/Mohwan-1/YouTube-Creator-Workflow-Automation/issues)

---

## 📊 프로젝트 통계

- **총 코드 라인**: ~1,800 줄 (index.html)
- **HTML**: ~600 줄
- **CSS**: ~600 줄
- **JavaScript**: ~600 줄
- **파일 수**: 12개 (문서 포함)
- **외부 의존성**: 3개 (Bootstrap, Font Awesome, Google Fonts)
- **API 연동**: 2개 (Gemini, AdSense)

---

## 🔄 최근 업데이트

### 2025-10-18
- ✅ 프로젝트 인덱스 문서 생성
- ✅ 전체 프로젝트 구조 분석 완료
- ✅ 기술 스택 및 아키텍처 문서화

### 이전 커밋 (Git 로그 기준)
```
27caa90 - 1차완성최종
322010f - 이미지 로딩 문제 완전 해결: 로고 및 파비콘 오류 수정
e7e34fc - 정식 SDI 로고 디자인 적용
ae97545 - 로고 표시 문제 완전 해결: CSS 로고로 대체
e6b7da5 - 로고 표시 문제 최종 해결: PNG 로고 적용
```

---

## 🎓 학습 자료

### 개발자를 위한 참고 자료
- **Google Gemini API 시작하기**: https://ai.google.dev/gemini-api/docs/quickstart
- **YouTube Data API 시작하기**: https://developers.google.com/youtube/v3/getting-started
- **Bootstrap 5 그리드 시스템**: https://getbootstrap.com/docs/5.3/layout/grid/
- **JavaScript Fetch API**: https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API
- **localStorage 사용법**: https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage

---

## 📌 빠른 참조

### 주요 파일 위치
```
index.html              # 메인 애플리케이션
  ├─ 라인 1-618        # HTML 헤더 + CSS
  ├─ 라인 619-1399     # HTML 바디 (UI)
  └─ 라인 1400-1850+   # JavaScript 로직

development_rules.md    # 개발 규칙
youtube_optimizer_prd.md# 제품 요구사항
README.md              # 프로젝트 설명
```

### 주요 함수 빠른 링크
```javascript
initializeApp()         // index.html:1403
startOptimization()     // index.html:1574
displayResults()        // index.html:1649
handleYouTubeLogin()    // index.html:1530
```

---

**📝 Note**: 이 문서는 프로젝트의 현재 상태를 정확히 반영하며, 개발 진행에 따라 지속적으로 업데이트됩니다.

**🔗 Related**: [README.md](../README.md) | [PRD](../youtube_optimizer_prd.md) | [Development Rules](../development_rules.md)
