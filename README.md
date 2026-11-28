# TRIPOD — Vercel 배포

정적 사이트입니다. 빌드 과정이 없습니다.

## 방법 1: Vercel CLI (가장 빠름)
1. Node.js 설치 후 이 폴더에서 터미널 열기
2. `npx vercel` 실행 → 로그인 → 질문에 엔터
3. 운영 배포: `npx vercel --prod`

## 방법 2: GitHub 연결
1. 이 폴더를 GitHub 저장소로 올리기
2. vercel.com/new 에서 저장소 Import
3. Framework Preset: Other, Build Command 비움, Output Directory 비움 → Deploy
