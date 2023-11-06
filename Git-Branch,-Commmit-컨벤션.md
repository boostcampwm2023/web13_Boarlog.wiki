## Branch 관리 전략

![image](https://github.com/boostcampwm2023/web13_TEAM_528/assets/79556112/af818ac5-ef59-49e6-af2b-a3a21246f57e)


```
main # 출시 가능한 production 코드를 모아두는 branch
ㄴ dev # 개발을 위한 코드를 모아두는 branch
	ㄴ feature # 새로운 기능을 추가하기 위한 branch
	ㄴ fix # 버그를 고치기 위한 branch
	ㄴ hotfix # 배포 후 긴급한 버그 수정을 위한 branch
	ㄴ refactor # 새로운 기능이나 버그 수정 없이 현재 구현을 개선하기 위한 branch
```

- `main`: 출시 가능한 production 코드를 모아두는 branch
- `dev`: 개발을 위한 코드를 모아두는 branch

### Branch **Naming 컨벤션**


용도에 맞게 branch명 앞에 아래의 `type`을 작성합니다. `type` 뒤에는 branch를 생성한 날짜 6자리를 숫자로 기입하고, `-` 로 구분하여 명령문(현재시제)으로 branch 작업 내용을 간략하게 작성합니다.

```jsx
/*브랜치 타입*/
feature: 새로운 기능을 추가하기 위한 branch
fix: 버그를 고치기 위한 branch
refactor: 새로운 기능이나 버그 수정 없이 현재 구현을 개선하기 위한 branch

// [type]/[date]-[name]
// ex) feature/231106-add-login-page
```

## Commit 컨벤션

- 모든 커밋 메세지는 명령문 (현재시제) 를 사용하여 작성합니다.
- 모든 커밋 메세지 앞에는 `type` 을 작성합니다.
- 모든 커밋 메세지 뒤에는 `issue` 번호를 작성합니다.

```jsx
/*커밋 태그 타입*/
feat : 새로운 기능을 추가한 경우
fix : 버그를 고친 경우
design : CSS 등 사용자 UI 디자인을 변경한 경우
refactor : 프로덕션 코드 리팩토링의 경우 (새로운 기능이나 버그 수정 없이 현재 구현을 개선)
docs : 문서를 수정한 경우
comment : 필요한 주석 추가 및 변경의 경우
chore : 위의 경우에 포함되지 않는 경우

/*
[type]: [commit message] #[issue number]

[detail]
*/

/*
feat: 로그인 UI 작업 #3

커밋에 대한 자세한 내용 입력
*/
```