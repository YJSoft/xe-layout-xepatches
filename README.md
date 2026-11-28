# XE Patches 레이아웃

XpressEngine 1.x용 반응형 레이아웃. 릴리스를 배포하는 프로젝트 사이트를 위해 만들었습니다. 메인 화면은 설정한 GitHub 저장소의 릴리스를 읽어 최신 버전, 보안 수정 목록, 다운로드를 보여 줍니다. [XE Patches](https://xe-patches.c01.kr/) 사이트에서 쓰고 있습니다.

## 설치

저장소 내용을 XE 설치 폴더에 그대로 복사합니다.

```
layouts/xe_patches/      PC 레이아웃 (반응형)
m.layouts/xe_patches/    모바일 레이아웃 (PC 레이아웃을 그대로 불러옴)
```

관리자 → 사이트 디자인 설정에서 PC·모바일 레이아웃으로 "XE Patches"를 고르고 메뉴(메인, 유틸리티, 푸터)를 연결합니다.

같은 디자인의 스킨이 따로 있습니다. 함께 쓰면 화면이 맞습니다.

- [게시판 스킨](https://github.com/YJSoft/xe-skin-board-xepatches)
- [회원 스킨](https://github.com/YJSoft/xe-skin-member-xepatches)
- [커뮤니케이션(쪽지·친구) 스킨](https://github.com/YJSoft/xe-skin-communication-xepatches) (회원 스킨 필요)

## 설정

레이아웃 설정 화면에서 정합니다. 비워 둔 항목은 표시하지 않거나 기본값을 씁니다.

| 설정 | 설명 |
| --- | --- |
| 사이트 이름 | 로고가 없으면 글자로 표시, 있으면 로고의 대체 텍스트. 비우면 사이트 제목 |
| 헤더 로고 / 푸터 로고 | 밝은 배경용(높이 32px) / 어두운 푸터용(높이 28px) 이미지 |
| 파비콘 (밝은 / 어두운 테마) | 브라우저 테마에 따라 바뀌는 PNG 파비콘. 비우면 관리자 화면의 사이트 파비콘 |
| GitHub 저장소 | `owner/name`. 비우면 릴리스 영역을 표시하지 않음 |
| 메인 제목 / 메인 소개 문장 | 최신 버전 번호 아래 문구 |
| 다운로드 영역 제목 / 설명 | 다운로드 영역 문구 |
| 푸터 문장 | 푸터에 크게 표시하는 한 문장 |
| 푸터 고지문 | 상표·라이선스 고지. 줄마다 한 문단, `a` `br` `strong` `em` `code` 태그 사용 가능 |
| 릴리스 갱신 토큰 | 아래 "릴리스 즉시 갱신"에 쓰는 비밀값 (32자 이상) |

모바일 홈 화면 아이콘은 관리자 → 시스템 설정의 모바일 홈 화면 아이콘을 씁니다.

## 메인 화면

시작 모듈이 페이지 모듈이면 메인 화면을 다음 순서로 구성합니다.

1. 최신 릴리스 번호와 메인 문구, 다운로드·변경 내역 버튼
2. 최근 릴리스 노트의 보안 수정 목록
3. 시작 페이지의 본문 (관리자에서 편집)
4. 다운로드 버튼, `git clone` 명령, 최근 릴리스 6개

보안 수정 목록은 정식 릴리스 노트에서 다음 형식의 줄을 읽습니다.

```
* [RVE-2026-49] 휴지통 목록의 닉네임 XSS 수정
* [CVE-2026-1234] ...
```

시작 페이지 본문에는 레이아웃의 섹션 스타일을 쓸 수 있습니다. XE Patches 사이트의 패치 예시, PHP 버전 눈금, 설치 요구사항 섹션을 [examples/index-page-sections.html](examples/index-page-sections.html)에 넣어 두었습니다.

## 릴리스 캐시

GitHub 릴리스 목록은 `files/cache/xe_patches/`에 6시간 동안 보관합니다. GitHub에 연결하지 못하면 이전 목록을 쓰고 30분 뒤 다시 시도합니다. 관리자의 "캐시파일 재생성"을 누르면 바로 다시 받아옵니다.

### 릴리스 즉시 갱신

릴리스를 발행할 때 `layouts/xe_patches/refresh.php`를 호출하면 캐시를 바로 갱신합니다. 레이아웃 설정에 "릴리스 갱신 토큰"을 넣고 같은 값을 호출하는 쪽에 둡니다.

```
curl -X POST -H "Authorization: Bearer $TOKEN" --data-urlencode "tag=1.2.3" https://example.com/layouts/xe_patches/refresh.php
```

| 응답 | 의미 |
| --- | --- |
| 200 | 캐시 갱신 |
| 409 | 보낸 태그가 GitHub 목록에 아직 없음. 잠시 후 다시 호출 |
| 502 | GitHub 연결 실패. 기존 캐시 유지 |
| 401 / 403 / 404 / 405 | 토큰 없음 / 토큰 불일치 / 토큰이나 저장소 미설정 / POST가 아님 |

GitHub Actions에서는 `release: published` 이벤트에서 위 요청을 보내고, 409를 받으면 몇 번 다시 시도하게 하면 됩니다.

## 요구 사항

- XpressEngine 1.x (PHP 5.3 이상)
- 릴리스 영역: PHP cURL 또는 `allow_url_fopen`, `files/cache/` 쓰기 권한
- 글꼴(Familjen Grotesk, IBM Plex Sans KR, JetBrains Mono)은 Google Fonts에서 불러옵니다.

## 라이선스

GPL-2.0-or-later. [NOTICE](NOTICE)에 포함된 다른 저작물의 고지가 있습니다.
