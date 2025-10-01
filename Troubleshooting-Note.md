

PATH 안에서 pyenv 관련 경로 찾기
```bash
echo $PATH | tr ':' '\n' | grep pyenv
현재 셸 환경에서 pyenv 경로가 어디 있는지, 순서를 확인합니다.

.venv/bin이 pyenv보다 앞에 있어야 자동 활성화가 정상 동작합니다.

```bash
grep -n 'pyenv' ~/.bashrc ~/.bash_profile ~/.profile /etc/profile /etc/bash.bashrc 2>/dev/null
```

/home/ben/.bashrc:118:# pyenv 초기화 설정
/home/ben/.bashrc:120:  export PYENV_ROOT="$HOME/.pyenv"
/home/ben/.bashrc:122:  eval "$(pyenv init --path)"
/home/ben/.bashrc:123:  eval "$(pyenv init -)"