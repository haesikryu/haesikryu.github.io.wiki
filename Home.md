# haesikryu.github.io 프로젝트 위키

## 프로젝트 개요

**저장소**: [haesikryu/haesikryu.github.io](https://github.com/haesikryu/haesikryu.github.io)  
**타입**: GitHub Pages 개인 블로그  
**프레임워크**: Jekyll  
**테마**: Chirpy  
**라이선스**: MIT License

## 프로젝트 설명

haesikryu.github.io는 GitHub Pages를 활용한 개인 블로그 사이트입니다. Jekyll의 Chirpy 테마를 기반으로 구축되어 있으며, 지속적 배포(CD) 워크플로우를 통해 자동화된 배포 시스템을 갖추고 있습니다.

## 기술 스택

### 프론트엔드
- **Jekyll**: 정적 사이트 생성기
- **Chirpy Theme**: Jekyll 기반의 블로그 테마
- **HTML/CSS/JavaScript**: 웹 표준 기술
- **Liquid**: Jekyll 템플릿 언어

### 배포 및 호스팅
- **GitHub Pages**: 무료 정적 사이트 호스팅
- **GitHub Actions**: CI/CD 자동화
- **Git**: 버전 관리

## 프로젝트 구조

```
haesikryu.github.io/
├── _config.yml          # Jekyll 설정 파일
├── _plugins/            # Jekyll 플러그인
├── _tabs/              # 탭 페이지 구성
├── index.html          # 메인 페이지
├── _data/              # 데이터 파일
├── _layouts/           # 레이아웃 템플릿
├── _includes/          # 재사용 가능한 컴포넌트
├── _sass/              # SCSS 스타일시트
├── assets/             # 정적 리소스 (이미지, JS, CSS)
└── README.md           # 프로젝트 설명서
```

## Chirpy 테마 특징

### 주요 기능
- **반응형 디자인**: 모바일과 데스크톱 환경 지원
- **다크/라이트 테마**: 사용자 선택 가능한 테마
- **검색 기능**: 사이트 내 포스트 검색
- **카테고리 및 태그**: 포스트 분류 시스템
- **TOC (Table of Contents)**: 자동 목차 생성
- **코드 하이라이팅**: 프로그래밍 언어별 구문 강조
- **댓글 시스템**: Disqus, Utterances 등 지원
- **RSS 피드**: 구독 기능
- **SEO 최적화**: 검색 엔진 최적화

### 설치 및 설정 과정

Jekyll Chirpy 테마는 RubyGems.org를 통해 설치할 수 있지만, 모든 기능을 사용하기 위해서는 다음 파일들을 추가로 복사해야 합니다:

```
.
├── _config.yml
├── _plugins
├── _tabs
└── index.html
```

## 배포 워크플로우

이 프로젝트는 **지속적 배포(CD)** 시스템을 구현하고 있습니다:

1. **코드 푸시**: 개발자가 main 브랜치에 코드를 푸시
2. **자동 빌드**: GitHub Actions가 Jekyll 사이트를 빌드
3. **자동 배포**: 빌드된 사이트가 GitHub Pages에 자동 배포
4. **실시간 업데이트**: 변경사항이 몇 분 내에 라이브 사이트에 반영

## 사용 방법

### 로컬 개발 환경 설정

```bash
# 저장소 클론
git clone https://github.com/haesikryu/haesikryu.github.io.git
cd haesikryu.github.io

# 의존성 설치
bundle install

# 로컬 서버 실행
bundle exec jekyll serve
```

### 새 포스트 작성

```bash
# _posts 디렉토리에 다음 형식으로 파일 생성
# YYYY-MM-DD-title.md

# 포스트 헤더 예시
---
title: "포스트 제목"
date: YYYY-MM-DD HH:MM:SS +/-TTTT
categories: [카테고리1, 카테고리2]
tags: [태그1, 태그2]
---
```

## 커스터마이징 옵션

### 기본 설정 (_config.yml)
- 사이트 제목, 설명, URL 설정
- 소셜 미디어 링크 구성
- 댓글 시스템 설정
- 애널리틱스 연동

### 테마 커스터마이징
- `_sass/` 디렉토리에서 스타일 수정
- `_layouts/` 에서 페이지 레이아웃 변경
- `_includes/` 에서 컴포넌트 수정

## 유지보수 및 업데이트

- **자동 업데이트**: 저장소는 Chirpy 테마의 최신 릴리스와 자동으로 동기화
- **이슈 리포팅**: 문제 발생 시 [원본 테마 저장소](https://github.com/cotes2020/jekyll-theme-chirpy/)에서 피드백 제공
- **문서 참조**: [테마 공식 문서](https://github.com/cotes2020/jekyll-theme-chirpy/wiki) 활용

## 장점

1. **무료 호스팅**: GitHub Pages를 통한 무료 웹사이트 호스팅
2. **자동화된 배포**: 코드 변경 시 자동 빌드 및 배포
3. **SEO 친화적**: 검색 엔진 최적화된 구조
4. **커뮤니티 지원**: 활발한 Jekyll 생태계
5. **버전 관리**: Git을 통한 모든 변경사항 추적

## 참고 자료

- [Jekyll 공식 문서](https://jekyllrb.com/)
- [Chirpy 테마 문서](https://github.com/cotes2020/jekyll-theme-chirpy/wiki)
- [GitHub Pages 가이드](https://docs.github.com/en/pages)
- [Markdown 문법 가이드](https://www.markdownguide.org/)

## 라이선스

이 프로젝트는 **MIT License** 하에 배포됩니다. 자세한 내용은 저장소의 LICENSE 파일을 참조하세요.

---

*최종 업데이트: 2025년 7월 11일*