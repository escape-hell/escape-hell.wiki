# 컨벤션

```txt
커밋유형: 제목 #이슈번호
```

```txt
커밋유형: 제목 #이슈번호

본문 3줄이하
```


## 커밋유형
- `feat:` 새로운 기능, 특징 추가
- `fix:` 수정, 버그 수정
- `design:` CSS 등 사용자 UI 디자인 변경
- `refactor`: 리프로덕션 코드, 리팩토링
- `etc:` 기타(아직 미 분류)
- `docs:` 문서에 관련된 내용, 문서 수정
- `chore:` 빌드 업무 수정, 패키지 매니저 수정, 패키지 관리자 구성 등 업데이트, 실제 코드 변경 없음
- `init`: 최초로 만든 브랜치를 연결

## 브랜치명 컨벤션
- `!HOTFIX:` 급하게 치명적인 버그를 고쳐야하는 경우. 하나의 브랜치만 사용합니다.
- `feature/기능명`

`master`와 `dev` 이외 모든 브랜치는 `merge`이후 삭제합니다.

# 서버 구동

```sh
npm start
```

```sh
npx tailwindcss -i ./src/index.css -o ./dist/output.css --watch
```

# 관련링크

## 프로젝트

[피그마 링크](https://www.figma.com/file/8P745EgxuVtyyZ0xnfELRV/%EC%9D%B4%EC%8A%A4%EC%BC%80%EC%9D%B4%ED%94%84%ED%97%AC?t=MxPxjEBRftvz0amk-6)

[노션링크](https://teamsparta.notion.site/230120-React-af89110ade9e4cef928834bb4f2d159c)

[S.A. 링크](https://www.notion.so/Escape-Hell-594ac847f0fe4296abcc467103af0d8d)

[깃헙 프로젝트](https://github.com/orgs/escape-hell/projects/1/views/1?layout=board)

[Supabase 링크](https://app.supabase.com/project/dqohqjrxoxnjmowqiulk)
