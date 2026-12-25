[English](README.md) | **한국어 (Korean)**

# Lusor 스킬

Lusor는 AI 에이전트를 위한 모바일 인프라입니다. 이 저장소는 [Agent Skills](https://agentskills.io) 형식의 Lusor 스킬 카탈로그입니다. Core 스킬은 본인 iPhone이나 Android에서 Lusor MCP 서버를 사용하는 방법을 에이전트에 안내합니다. App 스킬은 특정 모바일 앱을 다루는 방법을 안내합니다. Kits는 스킬과 실행 가능한 `@lusor/sdk` TypeScript 작업, JSON Schema, 실제 폰 검증 출력을 하나로 묶습니다. Claude Code, Cursor, OpenAI Codex는 이 카탈로그를 플러그인으로 설치할 수 있습니다.

이 저장소는 배포용 카탈로그입니다. 각 릴리스는 [`lusor-ai/lusor`](https://github.com/lusor-ai/lusor)에서 `skills/` 아래의 모든 폴더를 복사합니다. 스킬은 여기서 설치하고, 풀 리퀘스트는 `lusor-ai/lusor`에 열어 주세요.

## 설치

한국어 스킬을 한 언어만 깔끔하게 설치하려면 `lusor-ai` CLI를 사용하세요. 각 스킬에 한국어 `SKILL.ko.md`가 있으면 `SKILL.md`로 설치하고, 번역된 `references/*.ko.md`만 복사해 에이전트가 두 언어 복사본을 동시에 읽지 않도록 합니다.

```bash
npx lusor-ai skills install --lang ko
```

특정 스킬만 한국어로 설치하려면 `--skill`을 지정합니다.

```bash
npx lusor-ai skills install --lang ko --skill "<name>"
```

전체 카탈로그 선택기로 설치하거나 영어로 설치할 수도 있습니다.

```bash
npx skills add lusor-ai/skills
```

특정 스킬만 선택 설치:

```bash
npx skills add lusor-ai/skills --skill "<name>"
```

## 카탈로그 구조

| 경로 | 포함 내용 | 원본 |
|---|---|---|
| [`skills/core/`](./skills/core) | 폰 설정, 계정 한도, 플릿, 앱 데이터, 에이전트 작업, 화면 제어, 안전한 저장 로그인 참조를 위한 MCP 및 워크플로 스킬 | [`lusor-ai/lusor`](https://github.com/lusor-ai/lusor/tree/main/plugins/lusor/skills) |
| [`skills/apps/`](./skills/apps) | 조작 요소 위치, 동작하는 단계, 피해야 할 함정을 정리한 모바일 앱 스킬 | [`lusor-ai/lusor`](https://github.com/lusor-ai/lusor/tree/main/skills) |
| [`skills/kits/`](./skills/kits) | `SKILL.md`, 타입 지정 `@lusor/sdk` 러너, JSON Schema, 검증된 출력을 묶은 실행 가능한 결과 중심 작업 | [`lusor-ai/lusor`](https://github.com/lusor-ai/lusor/tree/main/kits) |

## 풀 리퀘스트를 여는 위치

- **모바일 앱 스킬**은 [`lusor-ai/lusor`](https://github.com/lusor-ai/lusor)에 제출합니다. 새 앱 스킬은 `skills-unverified/`에서 시작합니다. 형식, 범위 규칙, 실제 폰 검증 절차는 `skills/` 안의 README를 참고하세요.
- **Core MCP 및 워크플로 스킬**은 [`lusor-ai/lusor`](https://github.com/lusor-ai/lusor/tree/main/plugins/lusor/skills)의 `plugins/lusor/skills/` 아래에 제출합니다.
- **Kits**는 [`lusor-ai/lusor`](https://github.com/lusor-ai/lusor/tree/main/kits)의 `kits/` 아래에 제출합니다.

각 릴리스는 이 저장소 전체를 교체하므로 이 저장소의 풀 리퀘스트는 병합하지 않습니다.

## Lusor 크레딧 받기

Lusor는 새 앱 스킬을 실제 폰에서 검증해 메인 검증 카탈로그 `skills/`로 승격한 경우에만 2,500 Lusor 크레딧을 지급하며, `skills/`에 병합된 실질적인 검증 흐름 또는 참고 문서에 대해서만 500 크레딧을 지급합니다. 풀 리퀘스트를 열거나 `skills-unverified/`에 병합하는 것만으로는 0 크레딧이 지급됩니다. 조건, 풀 리퀘스트 체크리스트, 청구 방법은 [CONTRIBUTING.md](CONTRIBUTING.md)를 참고하세요.

## 스킬

### Core

| 스킬 | 설명 |
|---|---|
| [`lusor`](./skills/core/lusor) | 사용자가 iPhone 또는 Android 폰 제어, 모바일 앱 내 작업 실행, 앱 데이터 읽기 및 검색, 폰 연결 상태나 계정 권한 확인, 폰 플릿 관리, 화면 검사, 저장된 로그인 참조 사용, 또는 Lusor MCP 도구를 통한 폰 페어링을 요청할 때 사용합니다. |
| [`phone-app-data`](./skills/core/phone-app-data) | Lusor 앱 데이터 MCP 도구(lusor_map, lusor_scrape, lusor_search, lusor_crawl, lusor_check_crawl_status, lusor_interact, lusor_interact_stop)를 사용해 실제 iPhone 또는 Android 앱에서 화면 근거를 갖춘 텍스트, 구조화 JSON, 스크린샷, 영상, 다중 페이지 목록을 추출할 때 사용합니다. |
| [`phone-controls`](./skills/core/phone-controls) | 폰의 실시간 화면이나 UI 요소를 검사하거나, 정확한 직접 탭, 입력, 스와이프, 키 입력, 앱 실행을 수행하거나, 결정적 interact direct 또는 code 턴을 실행하거나, 보기 전용 라이브 뷰어를 열거나, 사용자 수동 조작 핸드오프를 진행할 때 사용합니다. |
| [`phone-fleet`](./skills/core/phone-fleet) | 여러 대의 폰 중에서 대상을 선택하거나, 플릿 상태와 실행 대기열을 확인하거나, 권한이 있는 클라우드 폰을 시작 또는 중지하거나, 클라우드 폰 초기화와 삭제를 관리하거나, 지원되는 무료 앱을 검색 및 설치하거나, 여러 기기에 걸친 실행 중인 작업을 정리할 때 사용합니다. |
| [`phone-secure-references`](./skills/core/phone-secure-references) | 앱에서 저장된 로그인 참조로 로그인해야 하거나, 전화번호, Agent Mail 수신함, Lusor Internet 위치, eSIM 같은 워크스페이스 리소스를 확인해야 하거나, 채팅에 비밀 정보를 노출하지 않고 자격 증명과 비공개 설정을 안전하게 핸드오프해야 할 때 사용합니다. |
| [`phone-setup`](./skills/core/phone-setup) | 사용자가 아직 Lusor에 연결된 폰이 없거나, 본인 iPhone 또는 Android 폰을 페어링하려고 하거나, 오프라인, 일시 정지, 사용 중, 연결 불가 상태의 폰 문제를 겪거나, Lusor MCP 시작 방법을 물을 때 사용합니다. |
| [`phone-tasks`](./skills/core/phone-tasks) | iPhone 또는 Android 폰에서 여러 단계를 거치는 작업을 Lusor의 자율 폰 에이전트(lusor_agent, lusor_agent_status, lusor_agent_reply, lusor_stop)에 맡기거나, 무료 앱을 설치하거나, 실행 중인 작업을 복구하거나, 사용자 승인과 수동 조작 핸드오프를 조율할 때 사용합니다. |

### Apps

앱 스킬은 실제 폰에서 Lusor 실행이 작업을 완료하면 검증됩니다. 실행 기록은 스킬 옆의 `verification.json`에 있습니다. 검증된 앱 스킬은 [browseapps.sh](https://browseapps.sh/)에서 둘러볼 수 있습니다.

| 스킬 | 플랫폼 | 실제 폰 검증 | 설명 |
|---|---|---|---|
| [`airbnb`](./skills/apps/airbnb) | Android, iPhone | 2026-12-10 검증 | Android와 iPhone용 Airbnb 앱에서 숙소를 검색하고 비교합니다. 목적지, 날짜, 인원으로 숙소를 찾거나 가격과 편의시설로 필터링하고, 숙소 가격과 평점, 상세 정보를 읽거나 지도와 목록 보기를 전환할 때 사용합니다. |
| [`amazon-shopping`](./skills/apps/amazon-shopping) | Android, iPhone | 2026-12-08 검증 | Android와 iPhone용 Amazon Shopping 앱을 탐색하고 자동화합니다. Amazon 검색, 가격 필터링, 상품 탐색, 장바구니 담기, 결제 흐름을 다룰 때 사용합니다. |
| [`baemin`](./skills/apps/baemin) | Android, iPhone | 2026-12-24 검증 | Android와 iPhone용 배달의민족(Baemin) 앱에서 음식점, 메뉴, 가격, 배달 예상 시간, 배달팁을 조회합니다. 한국 내 읽기 전용 음식 배달 검색에 사용하며 장바구니 담기, 주문, 결제, 로그인 전에는 반드시 멈춥니다. |
| [`best-buy`](./skills/apps/best-buy) | Android, iPhone | 2026-12-08 검증 | Android와 iPhone용 Best Buy 앱에서 전자제품과 상품을 검색하고 비교합니다. 상품 찾기, 결과 필터링 및 정렬, 상품명·모델명·SKU·가격·평점·픽업 또는 배송 옵션 확인에 사용합니다. |
| [`booking-com`](./skills/apps/booking-com) | Android, iPhone | 2026-12-08 검증 | Android와 iPhone용 Booking.com 앱에서 숙소를 검색하고 비교합니다. 목적지, 날짜, 인원으로 호텔이나 아파트를 찾고 가격, 평점, 예산으로 정렬·필터링하며 숙소 점수, 리뷰, 가격, 세금을 확인할 때 사용합니다. |
| [`catchtable`](./skills/apps/catchtable) | Android, iPhone | 2026-12-24 검증 | Android와 iPhone용 캐치테이블(CatchTable) 앱에서 음식점을 검색하고 메뉴, 평점, 예약 가능 시간과 현재 웨이팅 상태를 확인합니다. 한국 내 읽기 전용 맛집 탐색과 빈자리 조회에 사용하며 예약 확정, 웨이팅 등록, 예약금 결제, 로그인 전에는 멈춥니다. |
| [`coupang`](./skills/apps/coupang) | Android, iPhone | 2026-12-24 검증 | Android와 iPhone용 쿠팡(Coupang) 앱에서 상품을 검색하고 가격 비교, 로켓배송 배지, 상품평을 확인합니다. 한국 내 읽기 전용 쇼핑 조사에 사용하며 장바구니 담기, 구매, 결제, 와우 멤버십 변경, 로그인 전에는 멈춥니다. |
| [`discord`](./skills/apps/discord) | Android, iPhone | 2026-12-08 검증 | Android와 iPhone용 Discord 앱을 열고 환영 화면과 Log In 화면을 처리합니다. Discord 서버, 채널, 메시지, 다이렉트 메시지 관련 작업에서 사용자 계정 로그인이 먼저 필요함을 안내할 때 사용합니다. |
| [`doordash`](./skills/apps/doordash) | Android, iPhone | 2026-12-08 검증 | Android와 iPhone용 DoorDash 음식 배달 앱을 열고 탐색합니다. 음식점이나 매장 찾기, 메뉴·가격·배달비·배달 시간 읽기, 주문 확인과 로그아웃 시 표시되는 로그인 화면 처리에 사용합니다. |
| [`ebay`](./skills/apps/ebay) | Android, iPhone | 2026-12-08 검증 | Android와 iPhone용 eBay 앱에서 매물을 검색하고 비교합니다. 상품 찾기, 결과 필터링 및 정렬, 매물 제목·가격·배송비·예상 배송일·상품 상태·판매자 확인에 사용합니다. |
| [`etsy`](./skills/apps/etsy) | Android, iPhone | 2026-12-08 검증 | Android와 iPhone용 Etsy 앱에서 매물을 검색하고 비교합니다. 핸드메이드나 빈티지 상품 찾기, 가격·배송 등의 조건으로 필터링하기, 매물 제목·상점·가격·할인·리뷰 읽기에 사용합니다. |
| [`expedia`](./skills/apps/expedia) | Android, iPhone | 2026-12-08 검증 | Android와 iPhone용 Expedia 앱에서 숙소를 검색하고 비교합니다. 목적지, 날짜, 여행객 수로 호텔이나 숙소를 찾고 가격, 평점, 취소 정책으로 정렬·필터링하며 가격과 평점을 확인할 때 사용합니다. |
| [`gmail`](./skills/apps/gmail) | Android, iPhone | 2026-12-08 검증 | Android와 iPhone용 Gmail 앱에서 이메일을 읽고 검색합니다. 메일 찾기, 발신자·제목·날짜·본문 확인, 받은편지함이나 라벨 확인, 메시지 속 코드나 링크 읽기, 그리고 계정이 없을 때 나오는 설정 화면 처리에 사용합니다. |
| [`google-account`](./skills/apps/google-account) | Android | 2026-12-08 검증 | Android 기기에서 Google 계정을 추가하거나 로그인합니다(Settings > Accounts > Add account > Google 또는 앱 내부의 "Sign in with Google" / "Continue with Google"). 기기나 앱 안에서 사용자의 Google 계정 로그인이 필요할 때 사용합니다. |
| [`google-maps`](./skills/apps/google-maps) | Android, iPhone | 2026-12-08 검증 | Android와 iPhone용 Google Maps 앱에서 장소를 검색하고 상세 정보를 확인합니다. 장소·매장·주소 찾기, 평점·리뷰 수·카테고리·영업시간 읽기, 주변 카테고리 탐색, 길찾기 조회에 사용합니다. |
| [`instacart`](./skills/apps/instacart) | Android, iPhone | 2026-12-08 검증 | Android와 iPhone용 Instacart 앱을 열고 로그인 장벽을 처리합니다. Instacart 매장, 식료품, 상품 가격, 배달 주문 작업에서 콘텐츠를 보기 전에 사용자 계정 로그인이 필요함을 안내할 때 사용합니다. |
| [`instagram`](./skills/apps/instagram) | Android, iPhone | 2026-12-08 검증 | Android와 iPhone용 Instagram 앱을 탐색하고 자동화합니다. 프로필 탐색, 게시물 좋아요, 계정 팔로우, 사용자 검색, 스토리 및 릴스 조회 작업에 사용합니다. |
| [`kakaomap`](./skills/apps/kakaomap) | Android, iPhone | 2026-12-24 검증 | Android와 iPhone용 카카오맵(KakaoMap) 앱에서 장소를 검색하고 매장 상세 정보와 대중교통, 도보, 자동차 경로를 조회합니다. 내비게이션 안내 시작, 후기 작성, 위치 공유 없이 한국 내 읽기 전용 지도 및 길찾기 조회에 사용합니다. |
| [`kakaotalk`](./skills/apps/kakaotalk) | Android, iPhone | 2026-12-24 검증 | 사용자가 승인한 기기 내 작업 흐름에서 Android와 iPhone용 카카오톡(KakaoTalk) 앱의 채팅 읽기, 대화 검색, 메시지 초안 작성을 지원합니다. 읽기, 검색, 초안 작성까지만 수행하며 전송, 통화, 연락처 변경, 채팅방 나가기는 사용자에게 넘깁니다. |
| [`linkedin`](./skills/apps/linkedin) | Android, iPhone | 2026-12-08 검증 | Android와 iPhone용 LinkedIn 앱을 열고 로그인 장벽을 처리합니다. LinkedIn 프로필, 채용 공고, 게시물, 메시지, 피드 작업에서 콘텐츠를 보기 전에 사용자 계정 로그인이 필요함을 안내할 때 사용합니다. |
| [`lyft`](./skills/apps/lyft) | Android, iPhone | 2026-12-08 검증 | Android와 iPhone용 Lyft 앱을 열고 로그인 장벽을 처리합니다. Lyft 차량 호출, 예상 요금, 탑승 대기 시간 조회 시 지도를 보기 전에 사용자 계정 로그인이 필요함을 안내할 때 사용합니다. |
| [`naver`](./skills/apps/naver) | Android, iPhone | 2026-12-24 검증 | Android와 iPhone용 네이버(Naver) 앱에서 웹 검색 결과, 플레이스, 쇼핑 상품, 뉴스, 블로그를 검색합니다. 리뷰 작성, 댓글 게시, 위치 공유, 로그인 없이 한국 내 읽기 전용 검색과 장소 상세 조회에 사용합니다. |
| [`naver-map`](./skills/apps/naver-map) | Android, iPhone | 2026-12-24 검증 | Android와 iPhone용 네이버 지도(Naver Map) 앱에서 장소를 검색하고 평점, 영업시간, 메뉴를 읽으며 대중교통, 도보, 자동차 경로를 확인합니다. 내비게이션 시작, 리뷰 작성, 위치 공유 없이 한국 내 읽기 전용 지도 및 길찾기 조회에 사용합니다. |
| [`olive-young`](./skills/apps/olive-young) | Android, iPhone | 2026-12-24 검증 | Android와 iPhone용 올리브영(Olive Young) 앱에서 K뷰티와 헬스 상품을 검색하고 가격, 프로모션, 리뷰, 주변 매장 재고를 확인합니다. 읽기 전용 상품 및 매장 재고 조회에 사용하며 장바구니 담기, 주문, 결제, 로그인 전에는 멈춥니다. |
| [`reddit`](./skills/apps/reddit) | Android, iPhone | 2026-12-08 검증 | Android와 iPhone용 Reddit 앱을 열고 콘텐츠를 읽습니다. Reddit 게시물, 커뮤니티(서브레딧), 댓글, 추천 수, 검색 작업과 로그아웃 시 표시되는 로그인 장벽을 인식하고 처리할 때 사용합니다. |
| [`settings`](./skills/apps/settings) | Android, iPhone | 2026-12-08 검증 | Android와 iPhone의 기기 기본 설정(Settings) 앱을 탐색합니다. Wi-Fi, Bluetooth, 알림, 배터리, 저장 공간, 디스플레이, 소리, 접근성, 앱 권한 확인 및 변경, 기기 모델·OS 버전·소프트웨어 업데이트 상태 조회에 사용합니다. |
| [`slack`](./skills/apps/slack) | Android, iPhone | 2026-12-08 검증 | Android와 iPhone용 Slack 앱을 열고 인트로 화면과 워크스페이스 로그인 화면을 처리합니다. Slack 채널, 메시지, 스레드, 다이렉트 메시지 읽기 작업에서 사용자 워크스페이스 로그인이 먼저 필요함을 안내할 때 사용합니다. |
| [`spotify`](./skills/apps/spotify) | Android, iPhone | 2026-12-08 검증 | Android와 iPhone용 Spotify 음악 앱을 열어 음악과 팟캐스트를 찾고 재생합니다. 곡·아티스트·앨범·플레이리스트·팟캐스트 검색, 재생 및 일시정지, 라이브러리 확인과 로그아웃 시 나타나는 시작 화면 처리에 사용합니다. |
| [`target`](./skills/apps/target) | Android, iPhone | 2026-12-08 검증 | Android와 iPhone용 Target 앱에서 상품을 검색하고 비교합니다. Target 상품 찾기, 결과 필터링 및 정렬, 상품명·가격·할인가·평점·색상·픽업·배달·배송 옵션 확인에 사용합니다. |
| [`threads`](./skills/apps/threads) | Android, iPhone | 2026-12-08 검증 | Android와 iPhone용 Instagram의 Threads 앱을 열고 콘텐츠를 읽습니다. 스레드, 답글, 좋아요·리포스트 수, 프로필 조회, Threads 검색과 로그아웃 시 표시되는 로그인 화면 처리에 사용합니다. |
| [`tiktok`](./skills/apps/tiktok) | Android, iPhone | 2026-12-10 검증 | Android와 iPhone용 TikTok 앱을 탐색하고 콘텐츠를 읽습니다. For You 또는 Following 피드, 동영상 시청 및 내용 읽기, 좋아요·댓글·저장·공유 수, 크리에이터 프로필, 사운드, TikTok 검색 작업에 사용합니다. |
| [`uber`](./skills/apps/uber) | Android, iPhone | 2026-12-08 검증 | Android와 iPhone용 Uber 앱을 열어 차량 옵션, 예상 요금, 이용 내역을 확인합니다. 예상 요금이나 도착 시간 조회, 차량 유형 비교, 지난 여정 확인과 로그아웃 시 표시되는 로그인 화면 처리에 사용합니다. |
| [`uber-eats`](./skills/apps/uber-eats) | Android, iPhone | 2026-12-08 검증 | Android와 iPhone용 Uber Eats 앱을 열고 로그인 장벽을 처리합니다. Uber Eats 음식점, 메뉴, 식료품, 음식 배달 작업에서 콘텐츠를 보기 전에 사용자 계정 로그인이 필요함을 안내할 때 사용합니다. |
| [`walmart`](./skills/apps/walmart) | Android, iPhone | 2026-12-08 검증 | Android와 iPhone용 Walmart 앱에서 상품을 검색하고 비교합니다. 상품 찾기, 결과 필터링 및 정렬, 상품 가격·평점·리뷰 수·배송 옵션 확인에 사용합니다. |
| [`web-browser`](./skills/apps/web-browser) | Android, iPhone | 2026-12-08 검증 | Android 또는 iPhone의 Safari, Chrome, Brave, Samsung Internet, Firefox, Edge, Opera, DuckDuckGo 같은 모바일 웹 브라우저에서 웹사이트를 엽니다. 작업에서 웹사이트, 웹 주소, URL(예: example.com)을 지정하거나 브라우저에서 사이트를 열고 탐색할 때 사용합니다. |
| [`whatsapp`](./skills/apps/whatsapp) | Android, iPhone | 2026-12-08 검증 | Android와 iPhone용 WhatsApp 메신저 앱에서 채팅을 읽습니다. 채팅방이나 연락처 찾기, 최근 메시지 읽기, 그룹이나 상태 업데이트 확인과 초기 설정 전 표시되는 환영 화면 처리에 사용합니다. |
| [`x`](./skills/apps/x) | Android, iPhone | 2026-12-08 검증 | Android와 iPhone용 X(구 Twitter) 앱을 열고 콘텐츠를 읽습니다. 게시물, 프로필, 답글, 좋아요·리포스트 수 읽기, X 검색, 트렌드 확인과 로그아웃 시 표시되는 로그인 화면 처리에 사용합니다. |
| [`youtube`](./skills/apps/youtube) | Android, iPhone | 2026-12-08 검증 | Android와 iPhone용 YouTube 앱에서 동영상과 Shorts를 검색, 시청하고 상세 정보를 읽습니다. 동영상이나 채널 찾기, 제목·조회수·좋아요·댓글 읽기, Shorts 탐색, 구독 목록 확인에 사용합니다. |

### Kits

각 Kit은 `SKILL.md`, 실행 가능한 TypeScript `@lusor/sdk` 러너 (`run.ts`), JSON Schema (`output.schema.json`), 검증된 실제 폰 출력 (`sample-output.json`)으로 구성됩니다.

| 스킬 | 플랫폼 | 권한 | 설명 |
|---|---|---|---|
| [`airbnb-stay-finder`](./skills/kits/airbnb-stay-finder) | Android, iPhone | `read` | 목적지, 일정, 인원, 1박 상한가로 Airbnb 숙소를 검색하고, 카드에 표시된 총 숙박 금액과 1박 가격을 구분해 순위별 숙소 목록을 JSON으로 반환합니다. |
| [`amazon-price-compare`](./skills/kits/amazon-price-compare) | Android, iPhone | `read` | Amazon 쇼핑 앱에서 상품의 Buy Box 가격, 정가, 평점, 신품 및 중고 판매자 오퍼를 비교하며, 선택적으로 국가별 지역 라우팅을 지원합니다. |
| [`authenticated-purchase`](./skills/kits/authenticated-purchase) | Android, iPhone | `read`, `act`, `transact` | 모델에 노출되지 않는 워크스페이스 Vault 비밀 값으로 쇼핑 앱에서 인증된 구매를 진행하며, 주문 전에 반드시 사용자의 승인을 받기 위해 멈춘 뒤 승인 시에만 주문합니다. |
| [`mobile-qa-checkout`](./skills/kits/mobile-qa-checkout) | Android, iPhone | `read`, `act` | 고정 순서의 page.snapshot()과 스냅샷 참조 탭, StaleRefError 복구로 Swag Labs에서 전체 결제 QA 검사를 실행하고, 예상치 못한 화면이 나오면 AI 에이전트가 대신 이어받아 처리합니다. |
| [`tiktok-video-research`](./skills/kits/tiktok-video-research) | Android, iPhone | `read` | 특정 주제의 TikTok 영상을 조사해 크리에이터 표시 이름, 캡션, 반응 수치, 광고 여부, 구조화된 핵심 요약을 JSON으로 추출합니다. |

## 플러그인

저장소 루트는 세 가지 코딩 에이전트용 플러그인입니다. 각 플러그인은 `skills/core/`, `skills/apps/`, `skills/kits/`의 모든 스킬을 설치하고 Lusor MCP 서버를 연결합니다.

| 에이전트 | 매니페스트 |
|---|---|
| Claude Code | [`.claude-plugin/`](./.claude-plugin) |
| Cursor | [`.cursor-plugin/`](./.cursor-plugin) |
| OpenAI Codex | [`.codex-plugin/`](./.codex-plugin) |

Claude Code에서 설치하기:

```text
/plugin marketplace add lusor-ai/skills
/plugin install lusor@lusor-skills
```

## MCP 서버

Core 스킬은 `https://mcp.lusor.ai/mcp`의 Lusor 호스팅 MCP 서버를 호출합니다. `.mcp.json`과 `mcp.json`에 주소가 들어 있습니다. 에이전트가 처음 사용할 때 Lusor 계정으로 로그인합니다. 에이전트별 설정 단계는 [연결 가이드](https://docs.lusor.ai/connect)를 참고하세요.

## 라이선스

MIT. [LICENSE](LICENSE)를 참고하세요.

[Website](https://lusor.ai) · [Docs](https://docs.lusor.ai) · [Discord](https://discord.gg/9tET4gQPV4) · [X](https://x.com/lusor_ai)
