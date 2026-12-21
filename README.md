# CrossOver 오버워치 한국 서버 실행 오류 복구 가이드

이 패치는 macOS의 CrossOver에서 한국 오버워치가 시작 직후 종료되고 `E01300B0`이 기록되는 경우를 위한 것입니다. 검증한 환경은 Apple Silicon Mac에서 Rosetta로 x86_64 CrossOver 런타임을 실행한 경우입니다. 설치 프로그램은 필요한 Wine 파일과 아키텍처를 검사하고 인증서 체인 검증까지 통과해야 설치를 완료합니다.

## 진단과 수정 과정

1. 오류 로그에서 게임이 그래픽 화면을 만들기 전 약 3초 만에 `E01300B0`으로 종료되는 것을 확인했습니다.
2. Wine 추적에서 게임이 Nexon `gamescale64.dll`의 서명은 유효하다고 판단하지만, 인증서 체인이 잘못된 자체 서명 G4 루트에서 끝나는 것을 확인했습니다. 직후 게임 내부 예외가 발생했습니다.
3. 설치된 게임 파일의 서명에서 교차 서명 G4 인증서를 추출하고, DigiCert Assured ID Root CA까지 서명이 연결되는지 검증했습니다.
4. CrossOver 엔진을 해당 보틀 안에만 복제해 인증서 선택을 조정했습니다. 검증 결과는 4단계 체인, `WinVerifyTrust=0`, 게임이 요구하는 루트 지문 일치였습니다.

## 이 패치가 하는 일

2026년 한국 서비스 전환 뒤 게임은 Nexon `gamescale64.dll`의 서명 인증서를 검사합니다. 이 검사는 신뢰 체인의 최상위 인증서 SHA-1이 아래 값과 일치해야 통과합니다.

```
0563B8630D62D75ABBC8AB1E4BDFB5A899B24D43
```

macOS에서 CrossOver가 인증서를 가져오는 순서 때문에, 같은 DigiCert G4 계열의 자체 서명 루트 인증서가 먼저 선택될 수 있습니다.

| 역할 | 인증서 SHA-1 |
| --- | --- |
| 게임이 요구하는 DigiCert Assured ID Root CA | `0563B8630D62D75ABBC8AB1E4BDFB5A899B24D43` |
| 필요한 DigiCert Trusted Root G4 교차 서명 인증서 | `A99D5B79E9F1CDA59CDAB6373169D5353F5874C6` |
| 잘못 선택될 수 있는 DigiCert G4 자체 서명 루트 | `DDFB16CD4931C973A2037D3FC83A4D7D775D05E4` |

패키지에 들어 있는 공개 교차 서명 인증서는 게임 파일의 서명에서 추출해 지문과 서명 관계를 확인한 것입니다. 설치 프로그램은 이를 보틀의 Windows 인증서 저장소에 넣고, 그 보틀에서만 잘못된 G4 루트를 후보에서 제외합니다. 기존 루트는 원상복구할 때 다시 넣습니다. Windows 서명 검사가 올바른 4단계 체인을 만들도록 하며, 서명 검증이나 안티치트를 끄지 않습니다. 게임 파일과 Nexon 안티치트 파일도 바꾸지 않습니다.

## 설치 전 확인

- macOS, CrossOver, Python 3, 시스템 기본 `clang`과 코드 서명이 필요합니다.
- CrossOver가 설치되어 있어야 합니다.
- 오버워치 보틀 안에 `_retail_/Overwatch.exe`가 있어야 합니다.
- 설치 중에는 대상 오버워치 보틀의 Wine 프로세스만 종료될 수 있습니다. 게임과 Battle.net을 닫은 뒤 실행하세요.

폴더 구성: `install.sh`는 설치, `uninstall.sh`는 원상복구, `installer.py`는 실제 설치 코드입니다. `native/`와 `probe/`에는 소스와 진단 도구가 있고 `certs/`에는 지문을 고정해 검증하는 공개 인증서가 들어 있습니다. `.gitignore`는 빌드 산출물과 임시 로그를 제외합니다. `.sh`는 macOS의 zsh에서 실행됩니다. Finder에서 더블클릭하면 실행 대신 편집기로 열릴 수 있으므로 Terminal에서 실행하세요.

설치 프로그램은 기본 설치 위치에서 CrossOver 앱과 오버워치 보틀을 자동으로 찾습니다. CrossOver 앱이 다른 위치에 있거나 오버워치 보틀이 여러 개라면 경로를 매번 명령행에 입력하는 대신 로컬 설정 파일에 저장할 수 있습니다. 개인 경로를 담는 `config.json`은 Git에서 제외됩니다.

저장소 폴더에서 예시 설정을 복사하고 실제 경로에 맞게 수정하세요.

```zsh
cp config.example.json config.json
```

```json
{
  "app": "/Applications/CrossOver.app",
  "bottle_dir": "~/Library/Application Support/CrossOver/Bottles/Overwatch",
  "dxmt_dir": ""
}
```

`app`: `CrossOver.app` 경로
`bottle_dir`: 오버워치 보틀 폴더 경로를 입력
- 보틀은 기본 `~/Library/Application Support/CrossOver/Bottles` 폴더 안에 있어야 하며, `bottle_dir`은 그 안의 여러 보틀 중 하나를 고르는 용도
- 홈 디렉터리는 `~`로 기입
- 상대 경로는 설정 파일이 있는 폴더를 기준으로 해석
- 설정 파일을 만들지 않으면 기본 위치 자동 탐지를 계속 사용

`dxmt_dir`(optional): dxmt 설치 폴더 직접 지정 (심볼릭 링크로 연결)
- 비워 두면 CrossOver에 포함된 DXMT를 복제해서 사용 (CrossOver 26.3 기준 v0.72 계열, 그림스보튼(Grimsvotn) 맵 로딩 화면에서 멈추는 문제가 있음_
- DXMT v0.80 이상에서 수정됨 ([3Shain/dxmt@589adb7](https://github.com/3Shain/dxmt/commit/589adb7))

- 주의: 링크된 뒤에는 DXMT를 다시 빌드해 `meson install`만 하면 바로 반영되므로, 그 전에 Battle.net과 오버워치를 모두 종료하세요. 
- 직접 빌드한 DXMT의 설치 폴더(`meson install` 결과로 `x86_64-windows`, `i386-windows`, `x86_64-unix`가 들어 있는 폴더)를 지정
- 직접 빌드하지 않아도 [DXMT 릴리스](https://github.com/3Shain/dxmt/releases)의 `dxmt-vX.YY.tar.gz`를 풀어서 나온 `vX.YY` 폴더를 그대로 지정하면 됨 (예: `"dxmt_dir": "~/dxmt/v0.81"`)
- 패치가 만든 비공개 런타임의 `runtime/lib/dxmt`를 그 폴더로 향하는 심볼릭 링크로 변환
- 원래 폴더는 `runtime/lib/dxmt.orig`로 보관
- `dxmt_dir`을 비우고 `./install.sh`를 다시 실행하면 되돌아감
- `--dxmt-dir`로 지정 가능

### DXMT 소스에서 빌드해서 연결하기

GitHub의 DXMT 소스를 받아 meson으로 빌드하고, 설치 폴더(`--prefix`)를 `dxmt_dir`로 지정하는 방식입니다. 최신 `main`을 쓰거나 DXMT를 직접 고쳐 볼 때 사용합니다.

1. 소스 받기

```zsh
git clone --recurse-submodules https://github.com/3Shain/dxmt.git ~/dev/dxmt
cd ~/dev/dxmt
```

2. 빌드 도구 준비 (한 번만): Xcode + Metal Toolchain, meson/ninja, llvm-mingw, x86_64용 LLVM 15, Wine 헤더가 필요합니다. 자세한 절차는 DXMT의 [docs/DEVELOPMENT.md](https://github.com/3Shain/dxmt/blob/main/docs/DEVELOPMENT.md)와 CI 설정(`.github/workflows/ci.yml`)을 따릅니다. 아래 예시는 이 도구들을 `toolchains/` 아래에 둔 경우입니다.

```zsh
xcodebuild -downloadComponent MetalToolchain   # metal 컴파일러가 없을 때
export PATH="$PWD/toolchains/venv/bin:$PWD/toolchains/llvm-mingw-<버전>-ucrt-macos-universal/bin:$PATH"
```

3. 64비트 + 32비트 빌드 후 설치 폴더로 설치

```zsh
meson setup --cross-file build-win64.txt --buildtype release --strip \
  -Denable_nvapi=true \
  -Dnative_llvm_path="$PWD/toolchains/llvm" \
  -Dwine_install_path="$PWD/toolchains/wine" \
  --prefix "$PWD/install" build
meson compile -C build && meson install -C build

meson setup --cross-file build-win32.txt --buildtype release --strip \
  -Dwine_install_path="$PWD/toolchains/wine" \
  --prefix "$PWD/install" build32
meson compile -C build32 && meson install -C build32
```

4. `config.json`에 설치 폴더를 지정하고 `./install.sh` 실행

```json
{
  "dxmt_dir": "~/dev/dxmt/install"
}
```

- 이후 소스를 고치면 Battle.net과 오버워치를 모두 끈 뒤 `meson compile`, `meson install`만 다시 실행하면 됩니다(`meson setup`은 처음 한 번만).
- meson 빌드 결과에는 `nvngx.dll`(DLSS)이 없습니다. 필요하면 `runtime/lib/dxmt.orig/x86_64-windows/nvngx.dll`을 `install/x86_64-windows/`에 복사하세요.
- 빌드가 번거로우면 [DXMT 릴리스](https://github.com/3Shain/dxmt/releases)를 풀어서 나온 폴더를 지정해도 됩니다.

## 설치 방법

1. Terminal을 엽니다.
2. 아래 명령을 실행합니다.
3. 완료되면 CrossOver 홈에서 Battle.net 또는 오버워치 항목을 실행합니다.

```zsh
cd ~/Downloads/crossover-nexon-overwatch-fix
./install.sh
```

출처를 확인할 수 없는 파일이라면 실행하지 마세요.

## 실행 전 점검과 고급 실행

아무것도 바꾸지 않고 탐지 결과만 보려면:

```zsh
python3 installer.py --check
```

`--check`는 설치 경로와 보틀 설정만 확인합니다. 기본 `config.json`이 있으면 그 경로를 사용하고, `--app` 또는 `--bottle-dir` 인수가 있으면 설정 파일보다 우선합니다. 실제 인증서 체인은 `./install.sh`가 검사하며, 이전에 설치한 보틀에서 중복 루트 인증서가 다시 등록됐다면 해당 인증서만 제거하고 다시 검증합니다.

CrossOver 앱과 보틀의 실제 경로를 지정하려면:

```zsh
python3 installer.py --app "/Applications/CrossOver.app" --bottle-dir "/Users/사용자이름/Library/Application Support/CrossOver/Bottles/Overwatch"
```

`사용자이름` 부분은 본인의 macOS 계정 이름으로 바꾸고, `Overwatch` 부분은 실제 보틀 폴더 이름으로 바꾸세요. 별도 설정 파일을 쓰려면 `--config "/경로/config.json"`을 지정할 수 있습니다.

## CrossOver 홈에서 실행하는 방법

기본 Battle.net 메뉴 항목의 `Type=Windows` 실행 방식은 CrossOver의 다른 로더를 사용할 수 있습니다. 그 경로에서는 Wine이 macOS 인증서를 다시 가져오면서 이 패치가 제외한 G4 루트가 다시 등록될 수 있습니다.

설치 프로그램은 대상 보틀의 Battle.net 및 오버워치 메뉴 항목을 `Raw` 형식으로 바꾸고, CrossOver가 보틀 안에 생성한 셸 실행기를 연결합니다. 따라서 CrossOver 홈에서 해당 항목을 실행해도 보틀의 사설 Wine 런타임으로 시작합니다.

CrossOver가 메뉴를 동기화하거나 업데이트하면 이 메뉴 항목이 다시 만들어져 변경 내용이 사라질 수 있습니다. 그 뒤 실행 오류가 다시 나타나면 Battle.net과 오버워치를 종료한 뒤 이 폴더에서 `./install.sh`를 다시 실행하세요. 제거 프로그램은 이 패치가 변경한 메뉴 항목의 필드만 설치 전 값으로 복원합니다.

메뉴 실행기에는 실행기를 만들 당시의 CrossOver 경로가 적혀 있습니다. 그 뒤 CrossOver를 옮겼거나, 내려받은 CrossOver를 격리 속성이 남은 채 실행해 macOS가 임시 위치(`AppTranslocation`)에서 실행한 경우에는 실행기가 사라진 경로를 가리킵니다. 이 상태에서 패치를 적용하면 CrossOver 홈에서 Battle.net과 오버워치가 열리지 않습니다. 설치 프로그램은 이런 실행기를 발견하면 설치를 중단하고, 격리 속성 제거와 `cxmenu --install`로 실행기를 다시 만드는 복구 명령을 안내합니다. `python3 installer.py --check`의 `메뉴 실행기` 항목에서도 미리 확인할 수 있습니다.

## 설치 후 확인

정상이라면 실행 직후 종료되지 않고, 새 오류 로그에 같은 `E01300B0`가 반복되지 않아야 합니다.

문제가 계속되면 다음 파일의 가장 최근 오류 로그를 함께 확인하세요.

```
~/Documents/Overwatch/Logs/errors/
```

로그에는 계정, 컴퓨터 정보, 경로가 들어갈 수 있습니다. 공개 장소에 올리기 전에는 이런 내용을 가리세요. 인증서 오류가 아닌 새 오류가 나온 경우에는 이 패치의 범위 밖일 수 있으므로, 가장 최근 파일명과 처음 나오는 오류 코드만 전달하면 다음 원인을 분리할 수 있습니다.

## 되돌리기

Terminal에서 이 폴더로 이동해 실행하세요.

```zsh
cd ~/Downloads/crossover-nexon-overwatch-fix
./uninstall.sh
```

설치 프로그램은 보틀 안 `overwatch-cert-fix/backups`에 설치 전 설정 백업을 만듭니다. 제거 프로그램은 이 패치가 추가한 환경 변수, Wine 경로 설정, 인증서 항목과 패치가 소유한 메뉴 항목 필드를 되돌리고, 설치 전 있던 루트 인증서도 복원합니다. 다른 보틀 설정이나 게임 파일은 건드리지 않습니다. 패치 파일과 백업은 이름을 바꿔 비활성 상태로 보관하므로 다시 설치할 수 있습니다.

## 유지 관리

이 패치는 CrossOver의 설치 파일을 변경하지 않고, 오버워치 보틀 안에 별도 Wine 런타임 복사본을 둡니다. APFS 복제본은 처음에는 약 1GB의 논리 용량으로 보일 수 있지만, 실제 추가 저장 공간은 변경된 부분만 사용합니다.

CrossOver 업데이트 뒤에도 이 보틀은 패치를 설치할 때 복제한 Wine 런타임을 사용합니다. 새 CrossOver 런타임으로 다시 적용하려면 먼저 `uninstall.sh`로 원상복구한 뒤 `install.sh`를 실행하세요. 설치 프로그램이 필요한 파일과 인증서 체인을 다시 검증합니다.

## 참고 문서

- [넥슨 오버워치 계정 및 서비스 FAQ](https://overwatch.nexon.com/support/faq/account)
- [Wine 11 호스트 인증서 가져오기 구현](https://github.com/wine-mirror/wine/blob/db11d0fe6a169c457e23d007e20404643d067aa8/dlls/crypt32/rootstore.c#L667-L800)
- [한국 오버워치 인증서 체인 분석](https://github.com/seolcu/overwatch-nexon-linux-fix/blob/main/docs/ANALYSIS.md)
