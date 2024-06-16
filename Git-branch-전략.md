# 1. 자신의 로컬에서 터미널을 열고 Clone합니다.

![image](https://github.com/Scanf-s/live_streaming_lists/assets/105439069/4f17cfce-98cd-48f7-8511-c03713204864)

```bash
git clone [URL] // 이 명령어는 EC2에 프로젝트 배포 시 사용 예정입니다. (최종적으로 main에 개발 내용 merge한 상태)
```

## 만약, 특정 branch에 대한 개발 내용이 적용된 프로젝트를 clone하고 싶다면, 다음 명령을 사용해주세요!!

```bash
git clone --branch <가져오고싶은 내용이 담긴 Branch이름> [URL]
```

# 2. 해당 프로젝트 폴더로 이동 후, Github에 설정된 모든 branch 정보를 가져옵니다.

> main, development, frontend, backend branch에 대한 정보를 가져오게 됩니다. (브랜치를 가져오는것이 아님)

![image](https://github.com/Scanf-s/live_streaming_lists/assets/105439069/c3d7993f-c6eb-4723-aed9-0fdcc88ca961)

# 3. 새로운 기능을 개발하기 위해, 새로운 브랜치를 생성합니다.

```bash
git checkout -b feature-1
git checkout -b [원하는Branch이름]
```

![image](https://github.com/Scanf-s/live_streaming_lists/assets/105439069/1999f1a8-691e-4d57-b033-f269e793c8f2)

# 4. 개발 후, 변경사항을 Commit 합니다.

```bash
git status // 반드시 어떤 파일이 올라가는지 확인해주세요
git add . // 만약 이상한 파일이 올라가있다면, .gitignore파일을 수정해주세요. 프로젝트 루트 폴더에 있습니다.
git commit -m "커밋 메시지"
```

![image](https://github.com/Scanf-s/live_streaming_lists/assets/105439069/1c0f6845-6fe9-48dc-ba9e-9a1b402f8093)

# 5. 원격 저장소 origin에 자신의 branch를 push 합니다.

```bash
git push origin feature-1
git push [원격저장소(origin)] [자신이생성한branch이름]
```

> 만약 원격 저장소 경로 origin이 설정되어 있지 않다면, 다음과 같이 설정합니다.
```bash
git remote add origin [레포지토리URL]
git push -u origin [자신이생성한branch이름]
```

![image](https://github.com/Scanf-s/live_streaming_lists/assets/105439069/825a446e-69a1-4ff7-b707-778375d791ac)

# 6. Github에서 PR을 생성합니다.

> Backend 관련 개발은, `Backend`에 PR합니다.
> Frontend 관련 개발은, `Frontend`에 PR합니다.

![image](https://github.com/Scanf-s/Django-youtube-restapi-project/assets/105439069/def58179-6a9d-4ba3-bf99-0101a5eaf960)

# 7. 반드시 코드리뷰 후 Merge 버튼을 누릅니다.

> branch rule을 적용해서, 특정 branch는 삭제되지 않도록 바꾸었습니다.
> code review 대상은 각자 맡은 파트의 동료를 1명 지정해주세요. 
> 만약, 피치 못할 사정이 있다면 다른 동료를 선택하셔도 됩니다.

![image](https://github.com/Scanf-s/live_streaming_lists/assets/105439069/38db4231-f476-419d-9ea5-61f7bb2d9c8f)

# 8. 만약 본인이 사용하는 브랜치가 아닌, 다른 Branch에서 Merge같은 변경사항이 일어난 경우

> 만약 본인이 사용하는 브랜치가 아닌 다른 브랜치에서 Merge가 일어났다면,
> 다음 명령어를 사용하여 로컬 브랜치를 최신 상태로 만듭니다. 

**여기서는 frontend 브랜치에서 작업 중이라고 가정합니다.**

만약, Frontend branch에 동료가 merge를 수행하였는데, 본인의 작업은 아직 못한경우

```bash
git checkout frontend
git pull origin frontend
```

충돌이 발생한경우, 잘 해결하시면 됩니다. (Chat GPT에게 물어보는것을 추천드립니다.)