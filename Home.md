## git 설정법

- 디렉토리 생성 후 `git init`
- github와 연동 `git remote add origin [github url]`

## 파일 추가

- 로컬 PC 에서 커밋
  - `git add -A` : staging 
  - `git commit -m "커밋명"` : 커밋
- 로컬 PC 에서 github 으로 올릴 때
  - `git push origin master`
- github 에서 로컬 PC 로 받을 때
  - `git pull origin master`