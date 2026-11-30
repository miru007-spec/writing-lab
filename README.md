# The Writing Lab — 영어 쓰기 수행평가 채점실

AI 채점 · 교사 점수 선택 · 세특 작성(NEIS 바이트) · 엑셀 평가결과 내려받기 웹앱

## 구성
- `index.html` — 앱 화면 (GitHub Pages)
- `config.js` — Supabase 주소와 publishable 키 (공개되어도 되는 값)
- Supabase — 로그인, 교사별 데이터 저장, AI 연결 함수(Claude API 키는 Supabase Secrets에만 저장)

## 동료 교사 추가
Supabase → SQL Editor에서 실행:
```sql
insert into public.allowed_users (email, note) values ('동료이메일@korea.kr', '이름');
```

## 주의
- Claude API 키(`sk-ant-…`)와 Supabase secret 키(`sb_secret_…`)는 이 저장소에 절대 올리지 마세요.
