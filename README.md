# github-test

GitHub 사용법, 저장소 설정, 커밋/푸시 흐름을 실험하기 위한 테스트 저장소입니다.

## 저장소 목적

이 저장소는 실제 서비스 코드보다는 Git과 GitHub 기능을 부담 없이 확인하기 위한 샌드박스입니다. 브랜치 생성, 커밋, README 수정, 원격 저장소 동기화 같은 기본 작업을 연습하는 데 사용할 수 있습니다.

## 연습하기 좋은 작업

- README 수정 후 커밋하기
- 새 브랜치 만들기
- Pull Request 흐름 확인하기
- 이슈와 커밋 연결하기
- `.gitignore` 동작 확인하기
- GitHub Pages 또는 Actions 테스트하기

## 추천 구조

```text
.
├── README.md
├── notes/
│   └── git-command.md
└── experiments/
    └── 실험용 파일
```

## 자주 쓰는 Git 명령

```bash
git status
git add README.md
git commit -m "docs: update README"
git push
```

## 현재 상태

현재 저장소는 README만 포함한 초기 상태입니다. GitHub 기능을 실험할 때는 목적별 폴더를 만들고, 실험 결과를 짧게 기록해두면 나중에 다시 확인하기 쉽습니다.
