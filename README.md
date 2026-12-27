# teamux

여러 Claude Code Agent를 팀으로 묶어 tmux에서 운영하는 도구입니다. 픽셀 아트 화면(TUI)에서 팀을 보고, Slack으로도 대화할 수 있습니다.

- **회의실**: 모든 팀의 리더와 한곳에서 이야기합니다. `@팀이름`으로 부르면 그 팀의 리더만 답합니다.
- **비서실**: 모든 팀의 토큰 사용량과 밀린 일을 살펴 알려 주고, 고칠 일을 권합니다. 비서를 두지 않아도 `teamux checkup`으로 토큰을 쓰지 않고 점검할 수 있습니다.

이곳은 Debian과 Ubuntu용 apt 저장소입니다. Mac에서는 [Homebrew](https://github.com/onsidequest/homebrew-tap)로 설치하세요.

## 설치

Debian 12 이상이나 Ubuntu 22.04 이상이 필요합니다(arm64, amd64). 한 번만 저장소를 등록하면 됩니다.

```
sudo apt update && sudo apt install -y curl
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://onsidequest.github.io/apt/teamux.asc | sudo tee /etc/apt/keyrings/teamux.asc > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/teamux.asc] mirror+https://onsidequest.github.io/apt/mirrors.txt stable main" | sudo tee /etc/apt/sources.list.d/teamux.list
sudo apt update && sudo apt install -y teamux
```

tmux는 함께 설치됩니다. [Claude Code](https://code.claude.com)는 따로 설치하고 로그인해야 합니다.

## 시작하기

```
teamux team create myteam --dir <작업 폴더>
teamux
```

- Claude에게 팀 관리를 맡기려면: `teamux install-skill`
- 비서실 만들기: `teamux office create` (비서도 Claude 토큰을 씁니다)
- Slack 연결: `teamux messenger add slack`

팀원은 매번 승인을 기다리지 않고 일합니다(Claude Code의 `auto` 모드가 기본). 맡길 폴더를 확인하고 쓰세요.

## 새 버전 받기

```
sudo apt update && sudo apt install -y --only-upgrade teamux
```

## 제거

```
sudo apt remove -y teamux
sudo rm /etc/apt/sources.list.d/teamux.list /etc/apt/keyrings/teamux.asc
```

팀과 메모리는 `~/.teamux`에 남습니다. 필요 없으면 직접 지우세요.

## 사용 조건

실행 파일만 배포합니다. 설치해서 사용할 수 있지만, 재배포하거나 고쳐서 배포할 수 없습니다. 아무런 보증 없이 제공합니다.
포함된 외부 라이브러리의 라이선스는 설치한 뒤 `/usr/share/doc/teamux/copyright`에서 볼 수 있습니다.
