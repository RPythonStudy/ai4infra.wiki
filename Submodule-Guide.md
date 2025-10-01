<!-- USER-GUIDE: 이 문서는 사용자 전용 Guide입니다. -->

# 문서목적
사용자가 wiki 등의 submodule이 포함된 특정 원격저장소(=프로젝트)를 git 버전관리 방법을 설명합니다.

# Cloning with Wiki
- Submodule(예시 wiki)과 프로젝트(예시 rpy-quarto-template)를 한번에 clone할려면 아래의 예시 명령을 이용할 수 있습니다.
- 해당 원격저장소의 주소로 변경하시고, 원하는 <프로젝트-폴더>를 지정하세요.
```
git clone --recurse-submodules https://github.com/RPythonStudy/rpy-quarto-template.git <프로젝트-폴더>
```
- clone 이후 git submodule status로 확인해보면 head가 branch를 가리키지 않고 detached 되어 커밋을 가리키고 있는 상태가 될수 있습니다. 이러한 상태에서는 wiki 문서를 수정하면 버전관리가 꼬이게 되므로 wiki 폴더에 들어가서 git checkout master로 head를 master branch를 가리키도록 한 후 wiki 문서를 수정해야 합니다.


# 원격저장소의 변경
- submodule의 원격저장소 변경은 아래의 예시 명령에서 연결하고자 하는 wiki 주소로 변경해서 프로젝트 루트에서 실행해야 합니다.

```bash
git submodule set-url wiki https://github.com/BenKorea/access-pet-data.wiki.git
```
- 이렇게 해야만 .gitmodules 파일이 올바르게 업데이트됩니다.

# Submodule 변경사항 푸쉬
- 수정, 스테이징, 커밋, push 과정을 진행한 후에
- 수퍼 프로젝트로 이동한 후
- 다시 수퍼프로젝트의 스테이징, 커밋, push를 진행해아 합니다.
- 그래야 submodule의 변경사항이 수퍼프로젝트에 반영됩니다.

# submodule wiki 변경사항 푸쉬 예시

```bash
# wiki 디렉토리에서 변경사항 커밋
git add .
git commit -m "Update wiki"
git push origin master    # 또는 main

# 상위 프로젝트로 돌아와서 submodule 커밋 반영
cd ..
git add wiki
git commit -m "Bump wiki submodule"
git push
```


# submodule 최신화
- 서브모듈의 변경사항을 반영하기 위해서는 다음 단계를 수행해야 합니다.
- 수퍼 프로젝트 디렉토리에서 다음 명령을 실행합니다.
```bash
git submodule update --remote wiki
```
- 하지만 이 명령은 서브모듈의 변경사항을 가져오지만, 수퍼 프로젝트의 커밋에는 반영되지 않습니다. 따라서 다음 단계를 추가로 수행해야 합니다.
```bash
git add wiki
git commit -m "Update wiki submodule"
git push
```
- 그런데 submodule의 head가 커밋을 가리키고 있었는지, 또는 submodule의 branch를 가리키고 있었는지에 따라 상황이 다릅니다.
