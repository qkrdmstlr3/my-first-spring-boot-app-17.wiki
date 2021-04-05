# 실전코딩 17조 회의록

- 브랜치 규칙

main <- dev <- feature/init  feature/dog

- commit 규칙

feat: 새로운 기능 추가
refactor: 코드 리팩토링
fix: 버그 수정
docs: 문서
chore: 환경설정 파일

```
[feat] 제목ㄲㄲ

내용
```

- PR 규칙
```
[feat] 제목ㄲㄲ

내용
```


- api > 
- 강아지 등록 > 제비뽑기에서 진 은식
    - HTTP STATUS : 409
    - POST /dogs

- 강아지 조회 4
    - name > 우철
        - GET /dogs/name/{name}
    - ownerName > 병준
        - GET /dogs/ownerName/{ownerName}
    - ownerPhoneNumber > 은식
        - GET /dogs/ownerPhoneNumber/{ownerPhoneNumber}
    - 위에 세개 전부 > 제령
        - GET /dogs/all/{name}/{ownerName}/{ownerPhoneNumber}

- 강아지 정보 수정 3
    - 강아지 정보 통째로 덮어쓰는 api > 우철
        - 안 들어온 정보는 유지
        - PATCH /dogs/all/name/{name}/ownerName/{ownerName}/ownerPhoneNumber/{ownerPhoneNumber}
    - kind만 수정하는 api > 병준
        - PATCH /dogs/kind/name/{name}/ownerName/{ownerName}/ownerPhoneNumber/{ownerPhoneNumber}
    - 진료기록 추가하는 api > 은식
        - PATCH /dogs/records/name/{name}/ownerName/{ownerName}/ownerPhoneNumber/{ownerPhoneNumber}
    - 존재하지 않을경우 xxx http status리턴
        - HTTP STATUS : 404
    -진료기록 변경
        -http status: 403
        